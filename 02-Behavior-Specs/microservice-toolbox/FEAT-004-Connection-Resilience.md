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

### Scenario 3: Canonical `LOGON`/`LOGOUT` Lifecycle & Lock-Free Hot Path
- **Given** an active `ManagedConnection` with WireTap disabled
- **When** a peer handshake completes and frames are written in steady state
- **Then** connection establishment logs `LOGON`, `Close()` logs `LOGOUT`, and steady-state `Write()` executes lock-free (`0 B/op, 0 allocs/op` in Go)

## 🛠️ Technical Constraints
- **Connection Modes**: `ModeBlocking` (bounded by `max_retries`), `ModeNonBlocking` (immediate return + background recovery), and `ModeIndefinite` (infinite `-1` retries until connected) match 1:1 across Go, Python, Rust, and C++17.
- **Logger Propagation**: `NetworkManager` propagates its non-owning `Logger` and `LocalTLSConfig` directly into `safe-socket` `SocketConfig`.

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
