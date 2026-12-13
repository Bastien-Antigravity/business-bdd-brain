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
# Feature: SafeSocket Connection Lifecycle

## Context
SafeSocket provides a polyglot length-prefixed TCP/TLS (including dual-mode `auto-hello`), UDP/RUDP, and Shared Memory (SHM) transport layer with role-segregated facades (`ClientSocket` via `CreateClient` / `CreateClientWithConfig`, `ServerSocket` via `CreateServer` / `CreateServerWithConfig`, plus legacy `Create` / `CreateWithConfig` / `CreateHybrid`), client-driven unilateral heartbeat liveness, and deterministic shutdown draining.
- **`ClientSocket` Lifecycle**: Enforces an explicit 4-state transition machine (`CLOSED -> OPENING -> OPEN -> CLOSING -> CLOSED`) so concurrent `Open()` calls never spawn duplicate sockets, `Close()` cancels in-flight `Open()` dials via `context.Context`, and steady-state `Read`/`Write` paths read the active transport lock-free via `atomic.Pointer`.
- **`ServerSocket` Lifecycle**: Protects listener state, `sync.WaitGroup` tracking, and `activeConns` registration under a single mutex so no connection can be registered once shutdown starts, enforces two-phase `HandshakeTimeout` -> `IdleTimeout`, and drains active handlers up to `ShutdownTimeout` before force-closing remaining sockets.

## Behavior

### Scenario: Successful connection establishment
- **Given** a SafeSocket server is listening via `ServerSocket` (`CreateServer` / `CreateServerWithConfig`)
- **When** a client initiates a connection via `ClientSocket` (`CreateClient` / `CreateClientWithConfig`)
- **Then** the server should accept the connection after validating any configured `HelloMsg` handshake (and mTLS leaf certificate binding if required) under the strict `HandshakeTimeout`
- **And** the server should upgrade the accepted connection to its post-handshake runtime `IdleTimeout`
- **And** the client's unilateral heartbeat mechanism should be activated at `IdleTimeout / 2.5` (while the server defaults to `HeartbeatInterval = 0`)

### Scenario: Client-driven unilateral heartbeat keeps connection alive
- **Given** an active SafeSocket connection exists
- **When** the client's heartbeat interval (`IdleTimeout / 2.5`) elapses
- **Then** the client should send a 0-length heartbeat frame
- **And** the server transport (`FramedTCPSocket.Read` / `ReadMessage`, `UdpSocket`, `ShmTransport`) should transparently consume the 0-length frame, refresh its read deadline, and remain active
- **And** the server MUST NOT spawn outbound heartbeat tickers unless explicitly configured with `HeartbeatInterval > 0`, preventing traffic storms and buffer stalls on write-only producer streams (e.g. `log-server`)

### Scenario: Silent/dead peer detection via read deadline expiration
- **Given** an active SafeSocket connection exists
- **When** the client becomes unresponsive and stops sending both application payloads and unilateral 0-byte heartbeat frames past the server's post-handshake `IdleTimeout` (`10m` local / `3m` Docker)
- **Then** the server's blocked read operation unblocks with `os.ErrDeadlineExceeded` (there is no application-level ping/pong exchange)
- **And** the server closes the connection and releases its active tracking entry

### Scenario: Deterministic graceful shutdown (Client & Server)
- **Given** an active SafeSocket client or server (SafeSocket has no wire-level application shutdown frame)
- **When** `ClientSocket.Close()` is called
- **Then** any in-flight `Open()` TCP/TLS dial context is cancelled immediately, background heartbeat / RUDP retry workers stop synchronously via `done` channels, and the underlying transport is closed (sending TCP FIN)
- **When** `ServerSocket.Close()` is called
- **Then** the server transitions to closing state, rejects further connection registrations, closes the listener, waits for active connection handlers to drain up to `ShutdownTimeout` (default `5s`), and force-closes any remaining connections via `closeOuter()` before returning

## Edge Cases
- Concurrent `Open()` calls from multiple goroutines (only one winner dials; others fail fast).
- `Close()` invoked concurrently while `Open()` is dialing or handshaking (dial context cancelled; newly established transport immediately closed).
- Network partition mid-frame or mid-heartbeat (incomplete TCP bodies close the socket fail-closed).
- Multiple clients connecting simultaneously while `ServerSocket.Close()` begins draining.
