---
microservice: flexible-logger
type: behavior-spec
feature_id: FEAT-004
status: active
tags:
- '#service/flexible-logger'
- '#domain/observability'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Object Pooling & Reference-Count Ownership Guards

## 🎯 Business Intent
- **User Story**: As a high-frequency systems developer, I want `LogEntry` allocations and Cap'n Proto arenas recycled safely across concurrent sinks so that logging minimizes Garbage Collection pauses without use-after-free or double-release corruption.
- **Problem Solved**: Reduces GC pressure on high-throughput paths while guaranteeing memory safety across fan-out and async pipelines.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Reusing Pooled LogEntry Objects
- **Given** `models.EntryPool` (`sync.Pool`)
- **When** `LogEngine` acquires an entry via `EntryPool.Get().(*models.LogEntry)` and calls `Reset()`
- **Then** all struct fields are zeroed, `pooled` is set to `true`, and atomic `refCount` is initialized to `1`

### Scenario 2: Atomic Retain/Release Underflow & Post-Zero Protection
- **Given** a pooled `LogEntry` dispatched through `MultiSink` or `AsyncSink`
- **When** each consumer calls `Retain()` before async/fan-out handoff and `Release()` upon completion
- **Then** the entry returns to `EntryPool` strictly once when `refCount` transitions `1 -> 0`
- **And** any accidental extra `Release()` on an already-released pooled entry is ignored safely and increments `models.DoubleReleaseCount()`, while `Retain()` after zero refuses to revive the entry, and unpooled struct literals never enter `EntryPool`

### Scenario 3: Cap'n Proto Arena Pooling (`msg.Release()`)
- **Given** `CapnpSerializer.Serialize` and `RemoteNotifier.serialize` allocating `capnp.SingleSegment(nil)`
- **When** packed wire marshaling completes
- **Then** `defer msg.Release()` returns the arena and backing buffer to `capnp`'s internal pools, reducing allocation overhead (`4 allocs/op`, `-58% B/op`) while transparently supporting >64KB messages

## 🛠️ Technical Constraints
- **Ownership Contract**: Every `interfaces.Sink.Write` MUST consume exactly one reference via `entry.Release()` on every path (success, serialization/I/O error, buffer drop, or closed sink), verified by `TestSinkOwnershipContract_AllBuiltInSinks`.

---
*Back-link: [[06-Microservices/Flexible-Logger-Hub]]*
