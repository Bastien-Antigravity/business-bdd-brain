---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-004
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Connection Resilience, Atomic Endpoints & 3-State Write Safety

## 🎯 Business Intent
- **User Story**: As a backend developer, I want inter-service connections (`conn_manager`) to recover autonomously with bounded exponential backoff, live `AppConfig` re-resolution, safe non-replay write semantics, and noise-controlled canonical logging.
- **Problem Solved**: Eliminates thundering-herd reconnect storms, prevents duplicate non-idempotent writes after mid-frame socket breaks, and avoids log flooding during downstream outages.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Clamped Exponential Backoff with Jitter & 3-Strike `AppConfig` Sync
- **Given** a `ManagedConnection` bound to an `AppConfig` capability (`ConnectCapability`)
- **When** reconnection attempts fail repeatedly
- **Then** delays scale exponentially with randomized jitter clamped strictly `<= max_delay` (`specs/test-vectors/transport_retry.json`)
- **And** every 3rd failed attempt triggers `AppConfig.Sync()` and refreshes the atomic `Endpoint` pointer
- **And** reconnect failures emit a `WARNING` on attempt 1 and at most once every `30s` (`DEBUG` in-between), emitting `ERROR` only when finite `max_retries` is exhausted

### Scenario 2: 3-State Write Outcome (`SafeSocket_SendEx`) & Zero Replay on `DELIVERY_UNKNOWN`
- **Given** an active `ManagedConnection` over `SafeSocket`
- **When** a write fails with `0` wire bytes sent (`NOT_SENT`)
- **Then** the connection closes the broken socket, reconnects inline (or triggers background recovery), and retries once
- **When** a write fails after `>0` wire bytes were transmitted (`DELIVERY_UNKNOWN`)
- **Then** the connection logs an `ERROR`, immediately invalidates/closes the socket, and returns `ErrDeliveryUnknown` / `DeliveryUnknownError` with **zero automatic replay**

### Scenario 3: Receive-Side Dead-Socket Invalidation & Non-Replay
- **Given** an active `ManagedConnection` over `SafeSocket` (or custom transport)
- **When** the remote peer disconnects or `Receive()` encounters a read error
- **Then** the connection atomically invalidates and closes the failed socket (CAS/pointer identity), emits `LOGOUT` and WireTap `-1`, and returns/raises the original read error with **zero silent receive replay**
- **And** the subsequent `Receive()` or `Write()` call reconnects cleanly without reusing the stale socket
- **And** calling `Close()` during a blocked `Receive()` immediately unblocks the reader without deadlocking concurrent `Write()` calls

### Scenario 4: Explicit Operational `ReconnectMode` (`BACKGROUND` vs `BLOCKING`) & Canonical Lifecycle
- **Given** a `NetworkManager` configured across Go, Python, Rust, or C++17
- **When** `max_retries == -1` with default `ReconnectMode::Background` (or explicit `WithReconnectMode(Background)`)
- **Then** disconnected `Write()` / `Receive()` performs one fast dial attempt, schedules at most one deduplicated background reconnect worker (respecting `max_retries`), and returns an error immediately without blocking the caller
- **When** finite `max_retries >= 0` (default `ReconnectMode::Blocking`) or explicit `WithReconnectMode(Blocking)` is configured
- **Then** disconnected `Write()` / `Receive()` blocks with clamped backoff/jitter until reconnected, `max_retries` is exhausted, or `Close()` immediately cancels the backoff wait
- **And** connection establishment logs `LOGON`, `Close()` logs `LOGOUT`, and steady-state Go `Write()` executes lock-free (`0 B/op, 0 allocs/op`)

## 🛠️ Technical Constraints
- **Connection Modes**: `ModeBlocking` (bounded by `max_retries`), `ModeNonBlocking` (immediate return + background recovery), and `ModeIndefinite` (infinite `-1` retries until connected) match 1:1 across Go, Python, Rust, and C++17.
- **Operational Recovery Modes**: `ReconnectBackground` (default when `max_retries == -1`) and `ReconnectBlocking` (default when `max_retries >= 0` or explicit opt-in) are consistent across Go, Python, Rust, and C++17; `Send()`/`Write()`/`Receive()` on a closed connection always fail fast with a closed-connection error.
- **Logger Propagation**: `NetworkManager` propagates its non-owning `Logger` and `LocalTLSConfig` directly into `safe-socket` `SocketConfig`.

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
