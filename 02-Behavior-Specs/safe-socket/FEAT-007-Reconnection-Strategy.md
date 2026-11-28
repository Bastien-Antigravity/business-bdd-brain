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

### Scenario 1: Fail-Fast Single-Attempt Client `Open()`
- **Given** a `ClientSocket` configured for an unreachable server endpoint
- **When** `client.Open()` is called (either directly or via `autoConnect: true`)
- **Then** `SocketClient.Open()` MUST perform a single dial attempt bounded by `connectTimeout` (`200ms` local / `500ms` remote / `100ms` SHM)
- **And** if dialing or the `hello` handshake fails, any partially opened connection MUST be closed and `Open()` MUST return the error immediately without sleeping in an internal retry loop

### Scenario 2: Delegated Backoff & Config Self-Healing in `conn_manager`
- **Given** a persistent microservice client managed by `microservice-toolbox/pkg/conn_manager` (`FEAT-004-Connection-Resilience`)
- **When** `SocketClient.Open()` fails or an established socket drops (`EOF` / broken pipe)
- **Then** `conn_manager` owns the exponential backoff retry schedule and re-reads updated peer endpoints from `AppConfig` after consecutive failures
- **And** upon successful reconnection, a fresh `SocketClient` is opened and performs the full `hello` handshake

## 🛠️ Technical Constraints
- **Single-Attempt Transport Layer**: `SocketClient.Open()` and `SocketConfig` MUST NOT implement autonomous infinite retry loops or hold `MaxRetries`/`RetryInterval` fields.
- **Fleet Resilience Owner**: All jittered exponential backoff and config refresh live in `microservice-toolbox/go/pkg/conn_manager`.
