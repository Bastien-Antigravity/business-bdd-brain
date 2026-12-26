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
# Feature: Connection Resilience & Reconnection Boundary

## 🎯 Business Intent
- **User Story**: As a microservice developer, I want transport primitives (`safe-socket`) to fail fast cleanly on dial/handshake errors while the fleet connection manager (`microservice-toolbox/conn_manager`) coordinates exponential backoff and live config self-healing.
- **Problem Solved**: Eliminates conflicting nested retry loops between `SocketClient.Open()` and `conn_manager`, ensuring bounded dial latency and single-source-of-truth self-healing.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Fail-Fast Single-Attempt Client `Open()` & State Machine Serialization
- **Given** a `ClientSocket` configured for an unreachable or slow server endpoint
- **When** `client.Open()` is called (either directly, concurrently from multiple goroutines, or via `autoConnect: true`)
- **Then** `SocketClient`'s 4-state lifecycle (`CLOSED -> OPENING -> OPEN -> CLOSING -> CLOSED`) allows only one in-flight dial attempt at a time (concurrent `Open()` calls fail fast immediately)
- **And** the dial attempt is bounded by `connectTimeout` (`200ms` local / `500ms` remote / `100ms` SHM) via `ConnectContext` / `ConnectTLSContext` so calling `Close()` cancels dialing immediately
- **And** if dialing or the `hello` handshake fails, any partially opened connection is closed and `Open()` resets to `CLOSED` and returns the error immediately without sleeping in an internal retry loop
- **And** once `OPEN`, steady-state `Read`/`Write` operations read the active transport lock-free via `atomic.Pointer`

### Scenario 2: Delegated Backoff & Config Self-Healing in `conn_manager`
- **Given** a persistent microservice client managed by `microservice-toolbox/pkg/conn_manager` (`FEAT-004-Connection-Resilience`)
- **When** `SocketClient.Open()` fails or an established socket drops (`EOF` / broken pipe)
- **Then** `conn_manager` owns the exponential backoff retry schedule and re-reads updated peer endpoints from `AppConfig` after consecutive failures
- **And** upon successful reconnection, a fresh `SocketClient` is opened and performs the full `hello` handshake

### Scenario 3: Reliable UDP (`SocketConfig{Reliable: true}`) Bounded In-Order Retransmission & Terminal Delivery Failure
- **Given** a `"udp"` or `"udp-hello"` session with `SocketConfig{Reliable: true}` wrapped by `ReliableConnection` (17-byte wire header `[Type:1][Seq:8][Ack:8]`)
- **When** datagrams arrive out of order, duplicate, or suffer packet loss
- **Then** the receiver buffers out-of-order packets in a bounded `reorderBuf` (window `rudpMaxWindow = 256`), suppresses duplicates, and delivers contiguous sequences in strict order via `readyQueue` (serialized under `readMu`)
- **And** the sender bounds unacknowledged in-flight packets to `rudpMaxWindow = 256` using `windowCond.Wait()` backpressure (woken on ACK, terminal failure, or `Close()`) and retries up to `15` times at `150ms` intervals
- **And** if an unacknowledged packet exhausts all retries, `ReliableConnection` transitions to a terminal failed state (`ErrDeliveryFailed`) surfaced on subsequent `Read`/`Write` calls rather than silently discarding the packet

## 🛠️ Technical Constraints
- **Single-Attempt Transport Layer**: `SocketClient.Open()` and `SocketConfig` MUST NOT implement autonomous infinite reconnect loops or hold `MaxRetries`/`RetryInterval` fields.
- **Fleet Resilience Owner**: All jittered exponential backoff and config refresh live in `microservice-toolbox/go/pkg/conn_manager`.
- **RUDP Scope**: Packet-level retransmission is scoped strictly to `SocketConfig{Reliable: true}` (`ReliableConnection`), bounded to `rudpMaxWindow = 256` (backpressure via `windowCond.Wait()`) and `15` retries × `150ms` with explicit terminal failure (`ErrDeliveryFailed`).
