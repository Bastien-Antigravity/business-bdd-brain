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
# Feature: Live Configuration Sync & RCU

## 🎯 Business Intent
- **User Story**: As a platform engineer, I want to update configuration settings (like feature flags or log levels) at runtime without restarting the service so that I can respond to incidents instantly.
- **Problem Solved**: Enables zero-downtime configuration updates using a non-blocking, thread-safe synchronization mechanism.

## ✅ Acceptance Criteria (Definition of Done)
- [x] Logic implemented according to scenarios (`ResolveCapability` and `getAddr` merge static `capabilities` with atomic `LiveConfig` overrides).
- [x] Unit and concurrency race tests pass for all scenarios (`src/core/config_test.go`, `src/core/capability_concurrency_test.go`, `src/network/protocol_correlation_test.go`).
- [x] RCU atomic swap (`RuntimeSnapshot`, `LiveConfig`, CAS `capabilities`) and zero-allocation `Get(section, key)` (`BenchmarkConfig_Get`) verified.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Non-Blocking Read (RCU)
- **Given** a high-throughput microservice performing 10k config reads per second
- **When** a remote `BROADCAST_SYNC` update arrives from the Config Server
- **Then** the library must perform an atomic pointer swap to the new configuration map
- **And** existing readers must continue to see their consistent snapshot without any locking overhead
- **And** new readers must immediately see the updated values

### Scenario 2: User Callbacks on Update
- **Given** an application has registered a callback for the key `log_level`
- **When** the `log_level` is updated via remote sync
- **Then** the library must trigger the registered callback with the new value
- **And** the callback must be executed in a non-blocking manner (or handled by the user's thread pool)

### Scenario 3: Authoritative Remote Propagation & Offline Rejection (Production / Test)
- **Given** a service running in "production" or "test"
- **When** the application calls `cfg.Set(updates)`, `cfg.SetSingle(section, key, val)`, or `cfg.SetWithOutcome(updates, expectedVersion)`
- **Then** the library must push the delta to `config-server` via `PUT_SYNC` and wait for a correlated `ACK` (`WriteCommitted`, confirming an **in-memory** server commit; disk persistence on `config-server` is async/debounced) before applying the mutation locally
- **And** if `config-server` is offline, it must return `(WriteRejected, ErrConfigServerOffline)` without mutating local runtime state
- **And** intentional process-local overrides must be requested explicitly via `cfg.SetLocalOnly(updates)` (`WriteLocalOnly`)

## 🛠️ Technical Constraints
- **Concurrency**: MUST use `atomic.Pointer` (`RuntimeSnapshot`, `LiveConfig`, and lock-free CAS `capabilities`) for lock-free reads (`Get(section, key)` zero-allocation per `BenchmarkConfig_Get`).
- **Transport**: Remote sync MUST use the `safe-socket` dual-mode `auto-hello` framed TCP/mTLS protocol with `request_id` correlation and `(server_epoch, Version)` monotonicity checks.
- **Format**: Dynamic updates MUST use a flexible JSON-based key-value structure wrapped in Protobuf `ConfigMsg`.
