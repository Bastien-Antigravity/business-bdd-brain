---
microservice: distributed-config
type: note
status: active
tags:
- '#service/distributed-config'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# Feature: Resilience & Exponential Backoff

## 🎯 Business Intent
- **User Story**: As a SRE, I want the microservice to stay running even if the central Config Server is temporarily down so that my system is resilient to network partitions.
- **Problem Solved**: Prevents system-wide cascading failures when a central component is unreachable.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Initial Connection Failure (Production / Staging Cold Boot)
- **Given** a service booting in "production" or "staging" with a valid local/env seed satisfying `ValidateMandatoryServices()` and `ValidateUniquePorts()`
- **And** the Config Server is temporarily unreachable
- **When** `CloudStrategy.Load` attempts the initial connection (`network.NewClient`)
- **Then** it must log a `WARNING`, construct `network.NewDisconnectedClient(addr, cfg)`, validate mandatory services and unique endpoints, and launch background `Watch()` recovery with jittered exponential backoff (never blocking startup indefinitely)
- **And** if mandatory services, profile IP rules, or unique ports fail validation, it must fail fast immediately

### Scenario 2: Connection Loss (Runtime)
- **Given** an established connection to the Config Server
- **When** the connection is lost (Idle timeout or TCP reset)
- **Then** the single reader loop (`readLoop`) fails in-flight pending RPCs immediately and signals the `Watch()` supervisor
- **And** `Watch()` starts a jittered **Exponential Backoff** reconnection loop (`RetryBaseMS` up to `RetryMaxSec`)
- **And** readers continue using the last known `RuntimeSnapshot` / `LiveConfig` until the connection is restored

### Scenario 3: Restoration & Epoch-Aware Catch-up
- **Given** a library in "Offline" reconnection loop
- **When** the Config Server becomes reachable again
- **Then** the library must reconnect, start a fresh single reader loop, and request a bounded `GET_SYNC`
- **And** if `server_epoch` is unchanged, stale revisions (`version < current`) are rejected; if `server_epoch` changed (server restart), the new server's authoritative snapshot establishes the new revision baseline

## 🛠️ Technical Constraints
- **Backoff Algorithm**: MUST use a jittered exponential backoff (`src/network/backoff.go`) to avoid "Thundering Herd" problems.
- **Observability**: Must log connection establishment at `LOGON`, unexpected connection drops at `LOGOUT`, initial/throttled offline reconnect attempts at `WARNING` (rate-limited to once every 30s with intermediate retries at `DEBUG`), and successful `GET_SYNC` recovery at `INFO` level (per canonical 12-level logging standard & `FEAT-014`).
