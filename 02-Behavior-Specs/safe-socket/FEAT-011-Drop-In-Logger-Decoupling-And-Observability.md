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
# Feature: Drop-In Logger Decoupling & Tier-0 Observability

## 🎯 Business Intent
- **User Story**: As an ecosystem architect, I want `safe-socket` (Tier 0) to accept any Bastien-Antigravity logger (`flexible-logger`, `universal-logger`, `microservice-toolbox/logger`, `distributed-config/utils.Logger`, or a custom test recorder) directly in `SocketConfig.Logger` without importing upper-tier logging crates, without closing the caller's logger on socket teardown, and without risking recursive log storms when a logger itself uses `safe-socket` as its network sink.
- **Problem Solved**: Eliminates circular dependency traps between Tier-0 transport and Tier-2 logging libraries, enforces canonical 11-level logging at cold-path lifecycle checkpoints, and guarantees zero hot-path logging overhead or amplification loops.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Canonical 11-Level Non-Owning Logger Interface (`safesocket.Logger`)
- **Given** a caller passing any logger implementing the 11 active canonical Printf-style methods (`Debug`, `Stream`, `Info`, `Logon`, `Logout`, `Trade`, `Schedule`, `Report`, `Warning`, `Error`, `Critical`) into `SocketConfig.Logger`
- **When** the socket is created via `CreateClientWithConfig`, `CreateServerWithConfig`, or `CreateWithConfig`
- **Then** `safesocket.Logger` (defined in `src/models/logger.go`, type-aliased in `src/interfaces/logger.go` and root `safe_socket.go`) accepts `flexible-logger`, `universal-logger`, `microservice-toolbox/logger`, `distributed-config/utils.Logger`, and custom structs at compile time without adapter boilerplate
- **And** when `SocketConfig.Logger == nil`, `EnsureSafeLogger(nil)` returns a package-level zero-allocation `defaultNoOpLogger` singleton (`NoOpLogger`) without inspecting any `STRICT_LOGGER` environment variable
- **And** `safesocket.Logger` intentionally omits `Close()` so closing a `SocketClient` or `SocketServer` NEVER closes or mutates the caller-owned logger

### Scenario 2: Cold-Path Lifecycle Checkpoints & Zero Hot-Path Logging
- **Given** a `SocketClient` and `SocketServer` configured with a live `SocketConfig.Logger`
- **When** the server binds (`Listen()`), accepts and authenticates a peer (`Accept()`), rejects a malformed/unauthorized handshake, or shuts down (`Close()`), and the client dials (`Open()`), authenticates, or closes (`Close()`)
- **Then** `safe-socket` emits concise canonical cold-path logs:
  - `INFO`: Listener bound (`Listen()`), graceful shutdown start/complete (`Close()`), TLS mode degradation notice when `AutoTLSListener` falls back to local-only plaintext in `"auto"` mode.
  - `LOGON` / `LOGOUT`: Peer handshake accepted (`FromName` + `PeerVerification`), client connected/disconnected.
  - `WARNING`: Recoverable handshake/TLS rejection (e.g., non-local plaintext rejected, expired cert, `RequireVerifiedIdentity` failure, shutdown drain timeout exceeded).
  - `DEBUG`: Clean 0-byte health probe EOFs and low-level transport diagnostics.
- **And** steady-state `Send`, `Receive`, `Read`, `ReadMessage`, `Write`, and heartbeat ticker loops emit **zero** log calls — preventing log storms and preserving zero-alloc hot-path performance

### Scenario 3: Anti-Recursion Guarantee for Log Sinks Built on `safe-socket`
- **Given** a `flexible-logger` instance shipping packed Cap'n Proto `LoggerMsg` frames over a `safe-socket` TCP network sink to a receiver
- **When** the application logs messages through that `flexible-logger` instance and that same logger is injected into a separate `safe-socket` client/server pair
- **Then** cold-path lifecycle events ship cleanly as valid packed Cap'n Proto `LoggerMsg` frames while steady-state `Read`/`Write` data frames trigger zero additional logger writes, preventing infinite recursive logging loops (verified end-to-end by Zone-2 scenario `TestSafeSocketLoggerDropIn_NetworkSinkOverSafeSocketAntiRecursion` in `sandbox-testing/02-Scenarios/go/safe_socket_logger_dropin_test.go`)

## 🛠️ Technical Constraints
- **Zero Upper-Tier Imports**: `safe-socket` (Tier 0) MUST NEVER import `flexible-logger`, `universal-logger`, or `microservice-toolbox`.
- **Canonical 11 Active Levels Only**: Strictly `Debug`, `Stream`, `Info`, `Logon`, `Logout`, `Trade`, `Schedule`, `Report`, `Warning`, `Error`, `Critical` (matching `flexible-logger/src/models/level.go`; no `Warn`, `Fatal`, `Panic`, `Trace`, or `Close()`).
- **Zero `STRICT_LOGGER` Env Var**: Enforced mechanically by `SAFE_SOCKET_ENV_LEAK` in `./fleet.sh audit`.
- **Verification**: Zone-1 unit tests (`safe-socket/src/interfaces/logger_test.go`) + Zone-2 ecosystem drop-in & anti-recursion scenario tests (`sandbox-testing/02-Scenarios/go/safe_socket_logger_dropin_test.go`).
