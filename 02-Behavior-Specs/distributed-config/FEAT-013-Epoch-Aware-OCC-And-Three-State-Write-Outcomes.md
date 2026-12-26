---
microservice: distributed-config
type: note
status: active
tags:
- '#service/distributed-config'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
- '#domain/configuration'
- '#domain/networking'
---
# Feature: Epoch-Aware OCC & Three-State Write Outcomes

## 🎯 Business Intent
- **User Story**: As a microservice developer performing read-modify-write configuration updates across a distributed fleet, I want every mutation to carry explicit epoch/revision protection and report an unambiguous commit classification (`WriteCommitted`, `WriteRejected`, or `WriteLocalOnly`) so offline failures or concurrent writers never silently diverge local state from `config-server`.
- **Problem Solved**: Eliminates lost updates, split-brain silent local mutations during outages, stale snapshot regressions across `config-server` restarts, and race conditions in standalone local OCC mutations.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Authoritative Cloud OCC Write (`WriteCommitted` vs `ErrVersionConflict`)
- **Given** a client connected to `config-server` at `(server_epoch = "E1", version = 7)`
- **When** the caller executes `cfg.SetWithOutcome(updates, 7)` (or `DeleteKeysWithOutcome(deletions, 7)`)
- **Then** `network.Client` sends a `request_id`-correlated `PUT_SYNC` (or `DELETE_SYNC`) with `Version = 7` and waits bounded by `RequestTimeout`
- **And** upon server `ACK` (`version = 8`, `server_epoch = "E1"`), `CloudStrategy` applies the committed delta locally (unless `BROADCAST_SYNC` already advanced `>= 8`) and returns `(WriteCommitted, nil)` (confirming server **in-memory** acceptance; server disk flush is async/debounced)
- **And** if another peer already advanced the server to version `8`, `config-server` returns `ERROR` ("version mismatch"), `CloudStrategy` does NOT mutate local state, and returns `(WriteRejected, ErrVersionConflict)`

### Scenario 2: Zero Silent Degradation When `config-server` Is Offline
- **Given** a `production` or `test` client whose `config-server` connection is currently offline
- **When** the caller executes `cfg.SetWithOutcome(updates, ver)` or `cfg.DeleteKeysWithOutcome(deletions, ver)`
- **Then** `CloudStrategy` immediately returns `(WriteRejected, core.ErrConfigServerOffline)` WITHOUT mutating `RuntimeSnapshot` or `LiveConfig`
- **And** callers requiring an intentional process-local override MUST invoke `cfg.SetLocalOnly(updates)`, which returns `(WriteLocalOnly, nil)` without claiming distributed persistence

### Scenario 3: Epoch Changes & Monotonic Revision Self-Healing
- **Given** an active client holding `(server_epoch = "E1", version = 12)`
- **When** a delayed `BROADCAST_SYNC` or `GET_SYNC` arrives with `server_epoch == "E1"` and `version <= 12` (or `< 12` for full snapshots)
- **Then** `ConfigProtoHandler` rejects the stale frame without firing `onLiveConfUpdate` or regressing `RuntimeSnapshot`
- **And** when a frame arrives with a sequence gap (`version > 13`) or a new `server_epoch == "E2"` (restarted `config-server`), `onGapDetected` triggers an out-of-band `FullRefreshContext()` to atomically swap `RuntimeSnapshot` to the server's authoritative state

### Scenario 4: Single-Lock Atomic Standalone OCC
- **Given** a `standalone` configuration accessed concurrently by multiple writer goroutines
- **When** writers invoke `cfg.SetWithOutcome(updates, expectedVersion)` or `cfg.DeleteKeysWithOutcome(deletions, expectedVersion)`
- **Then** `core.Config.ApplyLocalSetWithOCC` and `ApplyLocalDeleteWithOCC` check `expectedVersion`, clone, update, and increment the revision under a single `writeMu` critical section — returning `(WriteLocalOnly, nil)` on match or `(WriteRejected, ErrVersionConflict)` on mismatch with zero TOCTOU race

## 🛠️ Technical Constraints
- **WriteOutcome Enum**: Strictly 3 states (`WriteRejected`, `WriteCommitted`, `WriteLocalOnly`) defined in `src/core/config.go` and aliased in root `distributed_config.go`.
- **Single-Reader Correlation**: `requestRouter` (`src/network/request_router.go`) generates zero-`fmt` `strconv.AppendUint` request IDs and wakes all waiting callers immediately upon disconnect or `Close()`.
- **Lock-Free Revision Reads**: `ConfigProtoHandler.GetLastSeenVersion()` and `core.Config.GetVersion()` read `atomic.Uint64` / `atomic.Pointer[RuntimeSnapshot]` with `0 B/op, 0 allocs/op`.
- **Verification**: `src/core/config_test.go` (`TestConfig_ApplyLocalSetAndDeleteWithOCC_ConcurrentRace`, `BenchmarkConfig_GetVersion`) and `src/network/protocol_correlation_test.go`.
