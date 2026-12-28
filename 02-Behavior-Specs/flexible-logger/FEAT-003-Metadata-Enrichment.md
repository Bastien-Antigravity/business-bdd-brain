---
microservice: flexible-logger
type: behavior-spec
feature_id: FEAT-003
status: active
tags:
- '#service/flexible-logger'
- '#domain/observability'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Metadata Enrichment & Caller Discovery

## 🎯 Business Intent
- **User Story**: As a DevOps engineer, I want every log entry to contain UTC timestamp, hostname, process ID, and accurate file/line/function attribution so that I can trace failures directly to source code without paying unnecessary stack-walk costs on high-throughput info streams.
- **Problem Solved**: Eliminates mystery logs while maintaining clear Separation of Concerns between low-level engine metadata (`flexible-logger`) and contextual key-value metadata maps (`universal-logger`).

## 🎬 Scenarios (Gherkin)

### Scenario 1: Startup-Cached System Metadata
- **Given** a `LogEngine` created via `factory.CreateLogEngine`
- **When** a log entry is acquired from `EntryPool`
- **Then** it automatically populates `Timestamp` (UTC), startup-cached `Hostname`, `ProcessID` (`ProcessIDStr`), `ProcessName`, and `LoggerName` with zero per-call OS syscalls

### Scenario 2: Profile-Driven & Error-Forced Caller Discovery
- **Given** a profile with `CollectCallerInfo: true` (`Developer`, `Standard`, `CloudNative`, `Audit`)
- **When** any enabled level is logged
- **Then** `LogEngine` invokes `runtime.Caller(3 + getCallerSkip())` so `Log()` and all 11 severity helpers produce identical `Filename`, `FunctionName`, `LineNumber`, and `PathName`
- **And** when `CollectCallerInfo: false` (`HighPerf`, `Async`, `NotifLogger`, `Minimal`), `runtime.Caller` is skipped for `Debug`..`Warning` (`source-context` / `0` / `runtime-caller-skipped`) and automatically activated for `ERROR` (`10`) and `CRITICAL` (`11`)

### Scenario 3: Explicit Polyglot Caller Injection & Metadata SoC
- **Given** a polyglot caller or facade (`universal-logger`) invoking `LogWithCaller(level, msg, file, line, function, module)`
- **When** explicit caller coordinates are supplied
- **Then** `LogEngine` populates `Filename`, `PathName`, `LineNumber`, `FunctionName`, and `Module` directly without walking the Go runtime stack
- **And** arbitrary key-value metadata maps (`AddMetadata`/`SetMetadata` formatting `[meta: k=v]`) remain strictly owned by `universal-logger` (`UniLog`), keeping `flexible-logger` drop-in compatible with foundation interfaces

## 🛠️ Technical Constraints
- **Atomic CallerSkip**: `SetCallerSkip(skip)` updates an atomic offset (`atomic.Int32`) so wrapper facades (e.g., `UniLog` setting `skip=2`) resolve the exact application call site under concurrent traffic.
- **100% UTC**: `LogEntry.Timestamp` always uses `time.Now().UTC()`.

---
*Back-link: [[06-Microservices/Flexible-Logger-Hub]]*
