---
microservice: flexible-logger
type: behavior-spec
feature_id: FEAT-002
status: active
tags:
- '#service/flexible-logger'
- '#domain/observability'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Sink Strategies (Lock-Free Async vs. Local Crash-Durable Audit)

## 🎯 Business Intent
- **User Story**: As a platform architect, I want to choose between lock-free asynchronous logging (where saturated buffers drop newest entries cleanly without stalling callers) and local crash-durable audit logging (`fsync` + blocking network stream) so that I can balance throughput and durability.
- **Problem Solved**: Resolves the trade-off between non-blocking hot-path latency and synchronous local crash durability.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Lock-Free Best-Effort Async (`AsyncSink`)
- **Given** a logger using an asynchronous profile (`Standard`, `HighPerf`, `CloudNative`, `Async`, `Minimal`, `NotifLogger`)
- **When** a log entry is submitted to `AsyncSink.Write`
- **Then** the caller enters a lock-free atomic `writeState` gate (zero mutexes), enqueues into the bounded channel, and returns immediately
- **And** if the bounded channel is saturated, `AsyncSink` drops the newest entry (`DropNewest`), releases its pool reference, increments `DroppedCount()`, and emits a throttled canonical `WARNING` diagnostic + `#telegram` alert

### Scenario 2: Local Crash-Durable Audit (`NewAuditLogger`)
- **Given** a logger using the `Audit` profile (`SyncOnWrite: true`, `BlockingConnect: true`, `SamplingRate: 1.0`)
- **When** a log entry is submitted
- **Then** it writes synchronously to `RollingFileWriter` with per-write `file.Sync()` (`fsync`), falling back to `os.TempDir()/emergency_audit.log` on primary file open failure
- **And** it writes directly through `WriterSink` over a `ModeIndefinite` SafeSocket TCP stream without an async buffer (remote delivery is one-way framed TCP without per-record server ACKs)

### Scenario 3: Multi-Sink Fan-Out & Structured Error Joining
- **Given** a `MultiSink` configured with multiple destinations (Console, File, Network)
- **When** a log entry is dispatched
- **Then** `MultiSink` retains `N-1` additional references so the entry is recycled to `sync.Pool` only after every child sink calls `Release()`
- **And** child errors are aggregated via `errors.Join` so a failure in one sink never blocks delivery to siblings and `errors.Is` classification (`ErrBufferFull`) remains exact

## 🛠️ Technical Constraints
- **Lock-Free Gate**: `AsyncSink` uses zero `sync.Mutex`/`sync.RWMutex` fields and drains all in-flight enqueuers atomically before closing its channel in `Close()`.
- **Bounded Drain**: `AsyncSink.Close()` enforces a configurable `drainTimeout` (default `2s`), reporting `nil`, `ErrDrainTimeoutAborted`, or `ErrWorkerShutdownStalled`.

---
*Back-link: [[06-Microservices/Flexible-Logger-Hub]]*
