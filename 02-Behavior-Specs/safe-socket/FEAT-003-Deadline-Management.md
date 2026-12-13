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

### Scenario 1: Unified Runtime Configuration & Hybrid Timeout Matrix (`ResolveRuntimeConfig` / `ResolveHybridTimeouts`)
- **Given** a socket created via `Create`, `CreateClient`, `CreateServer`, `CreateClientWithConfig`, `CreateServerWithConfig`, or `CreateHybrid`
- **When** `SocketClient` or `SocketServer` resolves runtime timing via the single authoritative `models.ResolveRuntimeConfig(...)` (`ResolvedSocketConfig`, delegating hybrid defaults to `ResolveHybridTimeouts(profile, role, IsDockerRuntime())`)
- **Then** default operational timeouts (`Deadline == 0 && !DisableTimeout`) MUST resolve consistently across client and server:
  - **Local TCP/TLS**: `60s` client (`24s` heartbeat) / `10m` server (`0` outbound heartbeat)
  - **Docker TCP/TLS**: `30s` client (`12s` heartbeat) / `3m` server (`0` outbound heartbeat)
  - **UDP**: `5s` (`HeartbeatInterval = -1` / `0` server)
  - **SHM**: `0` infinite wait (`DisableTimeout = true`)
  - **HandshakeTimeout (when unset)**: `200ms` local, `500ms` remote, `100ms` SHM
  - **ShutdownTimeout (when unset)**: `5s` server graceful drain default

### Scenario 2: Activity-Refresh on Data Flow & Explicit Custom Deadline Preservation
- **Given** a socket configured with an idle timeout of 5 seconds
- **When** a successful `Read` or `Write` operation occurs
- **Then** the absolute deadline for the socket should be pushed forward to `Now + 5 seconds` transparently
- **And** if the caller explicitly sets `SetReadDeadline(t)` or `SetWriteDeadline(t)` with a non-zero `time.Time`, internal `refreshReadDeadline()` / `refreshWriteDeadline()` calls MUST preserve that explicit deadline until cleared via `SetDeadline(time.Time{})` or `SetIdleTimeout(...)`

### Scenario 3: Heartbeat Scheduling (2.5x Ratio, Client-Driven Unilateral & Synchronous Worker Teardown)
- **Given** a client socket with a 60-second deadline
- **When** the connection is active
- **Then** `HeartbeatConnection` fires a background ticker at `60 / 2.5 = 24 seconds` (never faster than `minHeartbeatInterval = 10ms`)
- **And** it sends a zero-length heartbeat frame to refresh the peer's read deadline while servers remain passive (`HeartbeatInterval = 0`) by default
- **And** calling `SetIdleTimeout(d)` or `Close()` stops the existing heartbeat goroutine and synchronously waits on its `doneHeartbeat` channel before restarting or returning, preventing goroutine leaks

### Scenario 4: Infinite Wait (`DisableTimeout: true`, `Deadline < 0`, or `SetIdleTimeout(0)`)
- **Given** a socket configured with `DisableTimeout: true` or `Deadline: -1` (or `SHM` default), or updated at runtime via `SetIdleTimeout(0)`
- **When** the connection is opened or updated
- **Then** all internal activity-refresh timers and heartbeat tickers should be disabled
- **And** kernel-level deadlines should be cleared (`time.Time{}`)
- **And** the connection should remain open indefinitely during idle periods

### Scenario 5: Adaptive Heartbeat Threshold (Low Latency)
- **Given** a local TCP connection (`127.0.0.1`) with an idle timeout of `100ms` (at boot or after dynamic `SetIdleTimeout(100ms)`)
- **When** `HeartbeatConnection` evaluates `minThreshold`
- **Then** the library detects that `100ms` is below the `150ms` local threshold
- **And** it disables the heartbeat ticker to minimize latency overhead

## 🛠️ Technical Constraints
- **Single Resolver**: `models.ResolveRuntimeConfig` (`ResolvedSocketConfig`) is the authoritative timeout/heartbeat/handshake/shutdown resolver for both `SocketClient` and `SocketServer`.
- **Safety Ratio**: `Interval = Deadline / 2.5` (subject to floor `minHeartbeatInterval = 10ms`).
- **Adaptive Thresholds (`minThreshold`)**:
    - Network / Remote: `300ms`
    - Local: `150ms`
    - SHM: `50ms`
