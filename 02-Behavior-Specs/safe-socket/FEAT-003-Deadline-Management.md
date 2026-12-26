---
microservice: safe-socket
type: note
status: active
tags:
- '#service/safe-socket'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# Feature: Deadline & Heartbeat Management

## 🎯 Business Intent
- **User Story**: As a system administrator, I want connections to automatically detect peer failures via heartbeats and deadlines so that resources are not leaked by "zombie" connections.
- **Problem Solved**: Automates the "Activity-Refresh" pattern and provides failsafe heartbeats based on a safety ratio.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Unified Runtime Configuration & Hybrid Timeout/KeepAlive Matrix (`ResolveRuntimeConfig` / `ResolveHybridTimeouts`)
- **Given** a socket created via `Create`, `CreateClient`, `CreateServer`, `CreateClientWithConfig`, `CreateServerWithConfig`, or `CreateHybrid`
- **When** `SocketClient` or `SocketServer` resolves runtime timing via the single authoritative `models.ResolveRuntimeConfig(...)` (`ResolvedSocketConfig`, delegating hybrid defaults to `ResolveHybridTimeouts(profile, role, ResolveIsDocker(cfg))`)
- **Then** default operational timeouts (`Deadline == 0 && !DisableTimeout`) and TCP KeepAlive intervals MUST resolve consistently across client and server:
  - **Local TCP/TLS**: `60s` client (`24s` heartbeat) / `10m` server (`0` outbound heartbeat), `30s` TCP KeepAlive (`LocalTCPKeepAlivePeriod`)
  - **Docker TCP/TLS (`IsDocker: true` or `DOCKER_ENV == "true"`)**: `30s` client (`12s` heartbeat) / `3m` server (`0` outbound heartbeat), `15s` TCP KeepAlive (`DockerTCPKeepAlivePeriod`)
  - **UDP**: `5s` (`HeartbeatInterval = -1` / `0` server)
  - **SHM**: `0` infinite wait (`DisableTimeout = true`)
  - **HandshakeTimeout (when unset)**: `200ms` local, `500ms` remote, `100ms` SHM
  - **ShutdownTimeout (when unset)**: `5s` server graceful drain default

### Scenario 2: Activity-Refresh on Data Flow & Explicit Custom Deadline Preservation
- **Given** a socket configured with an idle timeout of 5 seconds
- **When** a successful `Read` or `Write` operation occurs
- **Then** the absolute deadline for the socket should be pushed forward to `Now + 5 seconds` transparently
- **And** if the caller explicitly sets `SetReadDeadline(t)` or `SetWriteDeadline(t)` with a non-zero `time.Time`, internal `refreshReadDeadline()` / `refreshWriteDeadline()` calls MUST preserve that explicit deadline until cleared via `SetDeadline(time.Time{})` or `SetIdleTimeout(...)`

### Scenario 3: Heartbeat Scheduling (2.5x Ratio, Zero-Wrap When Disabled & Single-Lock Writes)
- **Given** a client socket with a 60-second deadline
- **When** the connection is active
- **Then** `WrapConnectionWithHeartbeat` attaches `HeartbeatConnection` only when `interval > 0` (returning the raw `TransportConnection` with zero wrapper allocation when disabled, e.g., passive servers, SHM, UDP, or infinite wait; `SocketClient.SetIdleTimeout` dynamically attaches `HeartbeatConnection` later if a timeout above `MinHeartbeatThreshold` is enabled)
- **And** `HeartbeatConnection` fires a background ticker at `60 / 2.5 = 24 seconds` (never attached below transport `MinHeartbeatThreshold`: `50ms` SHM, `150ms` local, `300ms` remote) and sends a zero-length heartbeat frame to refresh the peer's read deadline while servers remain passive (`HeartbeatInterval = 0`) by default
- **And** when the inner transport implements `ImplementsSerializedFrameWrite() bool` (`FramedTCPSocket`, `ShmTransport`), `HeartbeatConnection.Write` delegates directly without acquiring a redundant outer `writeMu` lock
- **And** calling `SetIdleTimeout(d)` or `Close()` stops the existing heartbeat goroutine and synchronously waits on its `doneHeartbeat` channel before restarting or returning, preventing goroutine leaks

### Scenario 4: Infinite Wait (`DisableTimeout: true`, `Deadline < 0`, or `SetIdleTimeout(0)`)
- **Given** a socket configured with `DisableTimeout: true` or `Deadline: -1` (or `SHM` default), or updated at runtime via `SetIdleTimeout(0)`
- **When** the connection is opened or updated
- **Then** all internal activity-refresh timers and heartbeat tickers should be disabled
- **And** kernel-level deadlines should be cleared (`time.Time{}`)
- **And** on `ShmTransport`, atomic `idleTimeoutNs == 0` returns immediately from `refreshReadDeadline()` / `refreshWriteDeadline()` with zero `time.Now()` syscalls
- **And** the connection should remain open indefinitely during idle periods

### Scenario 5: Adaptive Heartbeat Threshold (Low Latency)
- **Given** a local TCP connection (`127.0.0.1`) with an idle timeout of `100ms` (at boot or after dynamic `SetIdleTimeout(100ms)`)
- **When** `HeartbeatConnection` evaluates `MinHeartbeatThreshold`
- **Then** the library detects that `100ms` is below the `150ms` local threshold
- **And** it disables the heartbeat ticker to minimize latency overhead

## 🛠️ Technical Constraints
- **Single Resolver**: `models.ResolveRuntimeConfig` (`ResolvedSocketConfig`) is the authoritative timeout/heartbeat/handshake/KeepAlive/shutdown resolver for both `SocketClient` and `SocketServer`.
- **Docker Detection**: Controlled strictly via `SocketConfig.IsDocker` (`*bool`) or `DOCKER_ENV == "true"` (`ResolveIsDocker`); never probes `/.dockerenv` or `CONTAINER`.
- **Safety Ratio**: `Interval = Deadline / 2.5` (subject to transport `MinHeartbeatThreshold` cutoff).
- **Adaptive Thresholds (`MinHeartbeatThreshold`)**:
    - Network / Remote: `300ms`
    - Local: `150ms`
    - SHM: `50ms`
- **Dynamic TCP KeepAlive**: `30s` local (`LocalTCPKeepAlivePeriod`) vs. `15s` Docker (`DockerTCPKeepAlivePeriod`).
