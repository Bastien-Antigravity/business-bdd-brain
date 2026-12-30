---
microservice: universal-logger
feature_id: FEAT-013
type: behavior-spec
status: active
tags:
- '#service/universal-logger'
- '#domain/observability'
- '#layer/library'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Drop-In Facade SoC, Embedded `DistConf` C ABI v1 & Zero-Alloc Polyglot Hot Paths

## 🎯 Business Intent
- **User Story**: As a platform engineer maintaining polyglot Go, Python, Rust, C++17, and Excel/VBA services, I want `universal-logger` to drop directly into every foundation layer with zero adapters, expose full `DistConf` C ABI v1 parity from a single Go runtime (`libunilog`), and suppress below-threshold logs in ~1 ns without crossing CGO or allocating heap memory.
- **Problem Solved**: Eliminates dual-Go-runtime crashes, scoped RSA key decryption mismatches in `DistConf_Decrypt`, stale Python `_min_level` drift on live config updates, Rust/C++ CGO overhead on suppressed logs, and mixed concerns between `universal-logger` and `flexible-logger`.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Zero-Adapter Foundation Drop-In & Strict 2-Tier SoC
- **Given** a `*UniLog` facade wrapping a `flexible-logger` engine with structured metadata (`mission_id=RC-009`)
- **When** `*UniLog` is injected directly into `safe-socket`, `distributed-config`, `microservice-toolbox` (`AppConfig`, `conn_manager`, `lifecycle.Manager`), and those components are torn down
- **Then** `*UniLog` must satisfy all 4 ecosystem `Logger` interfaces with zero adapters
- **And** `flexible-logger` must NOT expose `AddMetadata` (metadata maps belong strictly to `universal-logger`)
- **And** tearing down foundation components must never close the caller-owned `*UniLog`
- **And** post-teardown 0-arg logs containing literal `%` must preserve `%` verbatim, resolve caller filename via `SetCallerSkip(2)`, and append deterministic `[meta: ...]` tags

### Scenario 2: `AppConfig` Failover, Strict Live Level Reload & Anti-Recursion
- **Given** a `UniLog` session booted via `InitWithOptionsE(BootstrapOptions{AppConfig: ac, ...})` with `local.<svc>.log_dir`, `log_server`, and `notif_server`
- **When** 100 framed `app_echo` transfers and 100 `AppConfig` reads execute, live `logger.level` changes to `"ERROR"` followed by invalid `"WARN"`, and `log_server` fails over to a standby server via `LiveConfig`
- **Then** steady-state traffic must produce `< 40` log frames (zero hot-path recursion)
- **And** `"ERROR"` must fire `SetOnLevelChange` and suppress `INFO`, while `"WARN"` must be rejected via isolated `error_handler` keeping `ERROR`
- **And** `ERROR` logs must migrate live to the standby `log_server`, emit a Cap'n Proto `NotifierMsg` to `notif_server`, and persist to `local.<svc>.log_dir/<svc>.log`

### Scenario 3: Zero-CGO Live-Synced Level Gating (`UniLog_GetLevelPtr`)
- **Given** an active Python, Rust, or C++17 `UniLog` session initialized at `INFO`
- **When** `logger.level` is updated dynamically to `"ERROR"` via `set_config("logger", "level", "ERROR")` without registering a config-update callback
- **Then** the atomic C-heap pointer returned by `UniLog_GetLevelPtr` must update immediately to `10` (`ERROR`)
- **And** subsequent `DEBUG`/`INFO` calls must short-circuit locally in Python (`_level_ptr[0]`), Rust (`should_log()`), and C++17 (`should_log()` + `UNILOG_*` macros) without crossing CGO or allocating caller strings
- **And** session close/drop must null the cached pointer **before** calling `UniLog_Close`

### Scenario 4: Full Embedded `DistConf` C ABI v1 Parity & Self-Contained Header
- **Given** a compiled `libunilog` shared library and generated `libunilog/libunilog.h`
- **When** `scripts/parity-audit.py` and polyglot unit tests execute
- **Then** `libunilog/libunilog.h` must contain zero local `#include "..."` directives and must NOT export `UniLog_Config_Get_Safe`
- **And** all 20 `UniLog_*` (ABI v2) and all 21 `DistConf_*` (ABI v1) symbols must match across Python, Rust, C++17, and 64-bit VBA
- **And** `DistConf_GetABIVersion() == 1`, `DistConf_IsValid`, `DistConf_Decrypt` (handle-scoped `DecryptForHandle`), and empty-string `DistConf_Get` (`GetChecked`) must pass live runtime assertions

### Scenario 5: Measured Go Facade Benchmarks & Mechanical Dynamism Gate
- **Given** `src/logger/logger_benchmark_test.go` and `08-Squad-Agent` rule `UNILOG_ENV_OR_FALLBACK_LEAK`
- **When** `make bench` and `./fleet.sh audit --repo universal-logger --unreachable` execute
- **Then** `BenchmarkUniLog_SuppressedLevel` and `BenchmarkUniLog_ZeroArgNoMeta` must measure `0 allocs/op`
- **And** `./fleet.sh audit --repo universal-logger --unreachable` must report `0` compliance errors and `0` debloat advisories

## 🧪 Verification Mapping
- Zone-2 Drop-In Scenario: `sandbox-testing/02-Scenarios/go/universal_logger_dropin_test.go`
- Go Benchmarks: `universal-logger/src/logger/logger_benchmark_test.go` (`make bench`)
- Polyglot ABI & Runtime Audit: `universal-logger/scripts/parity-audit.py` (`make audit`)
- Mechanical Compliance Gate: `obsidian-brain/08-Squad-Agent/src/auditing/compliance/infra_rules.py` (`UNILOG_ENV_OR_FALLBACK_LEAK`)
- Linked ADR: [[ADR-009-Universal-Logger-RC-Zero-Alloc-Polyglot-Hot-Paths-DistConf-ABI-v1-Parity-And-Foundation-SoC]]
