---
microservice: flexible-logger
type: behavior-spec
feature_id: FEAT-001
status: active
tags:
- '#service/flexible-logger'
- '#domain/observability'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Log Level Filtering & Canonical Taxonomy

## 🎯 Business Intent
- **User Story**: As a developer, I want to control the verbosity of my logs across the canonical 12-level taxonomy (`NOTSET=0` through `CRITICAL=11`) so that I can manage log volume and storage costs without changing code.
- **Problem Solved**: Prevents log spam in high-traffic environments while enforcing a single canonical severity taxonomy across Go, Python, Rust, C++, VBA, `log-server`, and `watchdog-agent`.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Filtering by Minimum Level
- **Given** a logger configured with a minimum level of `INFO` (`3`)
- **When** the application sends a `DEBUG` (`1`) message
- **Then** the message is dropped early in `LogEngine` before formatting or pool acquisition
- **And** it is NOT dispatched to any Sinks or Notifiers
- **But** when the application sends an `ERROR` (`10`) message
- **Then** it is accepted and processed

### Scenario 2: Canonical 12-Level Hierarchy & Strict Parsing
- **Given** the canonical level constants in `src/models/level.go` (`NOTSET=0`, `DEBUG=1`, `STREAM=2`, `INFO=3`, `LOGON=4`, `LOGOUT=5`, `TRADE=6`, `SCHEDULE=7`, `REPORT=8`, `WARNING=9`, `ERROR=10`, `CRITICAL=11`)
- **When** validating configuration tokens via `ParseLevelStrict(token)`
- **Then** all 12 canonical tokens succeed (case-insensitive, trimmed) and non-canonical aliases (`WARN`, `CRIT`, `FATAL`, `TRACE`, `PANIC`) fail fast with an explicit error
- **And** hot-reload calls via `ParseLevel(token)` default unrecognized tokens safely to `LevelInfo`

### Scenario 3: Critical Severity Dispatch & Zero-Alloc 0-Arg Fast Path
- **Given** a message at `CRITICAL` level (`11`) or a 0-arg message containing literal `%` characters
- **When** logged via `Critical(...)` or `Info(msg)`
- **Then** `CRITICAL` bypasses probabilistic sampling (`math/rand/v2`) and dispatches through all active sinks and notifiers
- **And** 0-arg messages bypass `fmt.Sprintf` completely, preserving literal `%` characters without `%!(NOVERB)` corruption

## 🛠️ Technical Constraints
- **Performance**: Level filtering and lock-free `math/rand/v2` sampling MUST run before string formatting or `sync.Pool` acquisition.
- **Thread Safety**: `SetLevel` and `GetLevel` operate via lock-free atomics (`atomic.Uint32`) to allow concurrent runtime updates.

---
*Back-link: [[06-Microservices/Flexible-Logger-Hub]]*
