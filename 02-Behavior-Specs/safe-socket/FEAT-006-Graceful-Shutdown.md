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
# Feature: Graceful Shutdown

## 🎯 Business Intent
- **User Story**: As a developer, I want to close a socket without losing the last few messages in the OS buffer so that my application state remains consistent across restarts.
- **Problem Solved**: Prevents "Truncated Message" errors during service rolling updates.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Closing Outbound Stream Transport
- **Given** an active TCP/TLS socket
- **When** the application calls `Close()`
- **Then** the library closes the underlying `net.Conn` cleanly (sending a TCP FIN packet after any already-written kernel buffer data) and unblocks any concurrent blocked `Read` / `ReadMessage` calls

### Scenario 2: Deterministic Synchronous Termination of Background Workers
- **Given** an active connection or listener with background workers (`HeartbeatConnection` ticker, `ReliableConnection` RUDP retry loop, or `UdpListener` demux and session-reaper loops — reconnection orchestration lives externally in `microservice-toolbox/conn_manager`)
- **When** `Close()` is called
- **Then** each worker is signaled via its `stop` channel (protected by `sync.Once`)
- **And** `Close()` synchronously waits on each worker's `done` channel (`doneHeartbeat`, `retryDone`, `demuxDone`, `reaperDone`) before returning so zero background goroutines leak past `Close()`
- **And** if WireTap telemetry is active, `FlushTelemetry(timeout)` waits on a barrier event acknowledged by the lazy telemetry worker so all previously queued callbacks finish executing before timeout

### Scenario 3: Bounded Server Draining (`ShutdownTimeout`) & Client Dial Cancellation
- **Given** a running `SocketServer` with active connections or a `SocketClient` mid-dial in `Open()`
- **When** `SocketServer.Close()` is invoked
- **Then** the server atomically transitions to closing state under the same mutex governing `sync.WaitGroup` and `activeConns` registration (preventing any post-shutdown connection registration), closes the listener, waits for active handlers to drain up to `SocketConfig.ShutdownTimeout` (default `5s`), and force-closes any remaining active connections via `closeOuter()` before completing
- **When** `SocketClient.Close()` is invoked while `Open()` is dialing
- **Then** `Close()` cancels the in-flight TCP/TLS dial `context.Context` immediately (without waiting for the full connect timeout) and ensures any concurrently opened transport is closed immediately before returning to `CLOSED`

## 🛠️ Technical Constraints
- **Idempotency & Lifecycle Ordering**: `Close()` is safe to call concurrently or multiple times (`sync.Once` / state machine), never leaves orphaned transports, and releases all `mmap` regions (SHM) and file descriptors.
- **No `ForceClose()` API**: Bounded force-close of stalled server sessions is built directly into `SocketServer.Close()` via `SocketConfig.ShutdownTimeout`.
