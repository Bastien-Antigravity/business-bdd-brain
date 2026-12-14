---
microservice: config-server
type: note
status: active
tags:
- '#service/config-server'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# Feature: Atomic State Swap (Read Consistency)

## 🎯 Business Intent
- **User Story**: As a platform engineer, I want the Config Server to remain responsive even during large configuration updates, so that services reading the configuration never experience latency or "partial" updates.
- **Problem Solved**: Eliminates "Dirty Reads" where a service might see a half-updated configuration state.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Consistent Snapshot Reads
- **Given** a reader calling `Store.Get()` (or a client issuing `GET_SYNC` / `FULL_REFRESH`)
- **When** simultaneously a `PUT_SYNC` or `DELETE_SYNC` mutation occurs
- **Then** `Store.Get()` returns a consistent immutable snapshot 100% lock-free with zero allocations (`BenchmarkStore_Get`)
- **And** `GET_SYNC` calls `Store.GetWithVersion()` (brief `mu` lock, zero allocations per `BenchmarkStore_GetWithVersion`) under `s.broadcastMu` so the returned snapshot, `Version`, and subsequent broadcasts arrive in strict FIFO revision order

### Scenario 2: Atomic Update (Copy-on-Write) & Endpoint Uniqueness
- **Given** an existing configuration `S1`
- **When** a `PUT_SYNC` update `U` arrives
- **Then** `UpdateAtomicWithVersion` creates a sandbox copy of `S1`, applies `U`, and validates `validateUniqueStoreEndpoints` (rejecting colliding `IP:Port` payloads with `ConfigMsg_ERROR` without mutating `S1`)
- **And** upon success, atomically swaps `s.config.Store(&committed)` and increments `s.version`

### Scenario 3: Update Concurrency (Serialized Writers & Opt-in OCC)
- **Given** two simultaneous update requests from different clients
- **When** they attempt to write to the store
- **Then** the server serializes writes via `mu sync.Mutex` (with optional OCC check when `Version > 0`, returning `ErrVersionMismatch` / `version mismatch conflict` on divergence)
- **And** the final state reflects the committed monotonic version order

## 🛠️ Technical Constraints
- **Mechanism**: MUST use Go's `atomic.Pointer[ConfigMap]` for lock-free reads (`Store.Get()`) and `mu sync.Mutex` for serialized Copy-On-Write updates (`UpdateAtomicWithVersion`, `UpdateSectionWithVersion`, `ReplaceWithVersion`).
- **Efficiency**: Single-section administrative mutations (`UpdateSection`) clone only the modified section map (`BenchmarkStore_UpdateSection`).
