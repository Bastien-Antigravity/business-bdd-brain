---
microservice: flexible-logger
type: behavior-spec
feature_id: FEAT-007
status: active
tags:
- '#service/flexible-logger'
- '#domain/observability'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Declarative Profiles, AppConfig mTLS / Live-Endpoint Resilience & Throttled Drop Alerts

## 🎯 Business Intent
- **User Story**: As a platform operator, I want `flexible-logger` profiles to compose declaratively from `AppConfig`, enforce `local.<svc>.tls` mTLS on strict/remote links, migrate dynamically when `log-server` or `notif-server` shifts ports in `LiveConfig`, resolve log directories config-first, and surface internal faults and buffer drops using canonical 8-column severities without alert storms or false TimescaleDB `ERROR` noise.
- **Problem Solved**: Eliminates hardcoded rotation/path/IP fallbacks, broken `AppConfig = nil` mTLS wiring, stale static endpoints after peer restarts, raw unstructured stderr prints, and Telegram/TimescaleDB overflow storms.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Transport-Scoped `AppConfig` mTLS & Zero-Overhead `LiveConfig` Endpoint Failover
- **Given** a `ProfileSpec` supplied with `AppConfig` (or `*distributed_config.Config`) containing `capabilities.log_server`, `capabilities.notif_server`, `local.<svc>.tls`, and `common.tls_mode`
- **When** `BuildLogger` constructs network sinks and `RemoteNotifier`
- **Then** `conn_manager.NewNetworkManager` receives a non-mutating transport-scoped `AppConfig` propagating `CertFile`, `KeyFile`, `CAFile`, `VerifyClient`, and `TLSMode` (`strict` mTLS verified in `TestBuildLogger_StrictTLSModePropagatesLocalCerts`)
- **And** `liveCapWriter` incurs zero overhead on healthy `Write()` calls while refreshing `ManagedConnection.UpdateEndpoint` from `AppConfig.GetListenAddr` on write/reconnect errors — preserving `auto-hello:<service>` without clobbering `OnLiveConfUpdate`

### Scenario 2: Config-First Log Path & Rotation Dynamism
- **Given** `helpers.ResolveLogPath` and `ProfileSpec` (`FileSpec.{FilePath,LogDir,MaxBytes,MaxBackups}`, `AsyncDrainTimeout`, `DropAlertInterval`)
- **When** resolving file paths and tuning knobs on the cold path
- **Then** log path precedence strictly follows `FilePath` -> `LogDir` -> `AppConfig local.<svc>.log_dir` / `local.log_dir` -> `LOG_DIR` env -> `microservice-toolbox/go/pkg/utils.GetBaseDir()/logs`
- **And** zero `DOCKER_ENV`, `/var/log/fleet`, `127.0.0.1`, or `"application"` fallbacks exist (mechanically enforced by `FLEXIBLE_LOGGER_ENV_OR_FALLBACK_LEAK` in `./fleet.sh audit`)

### Scenario 3: Canonical 8-Column Diagnostics & Throttled `#telegram` Buffer-Drop Alerts
- **Given** an `AsyncSink` saturating under burst load or a `BuildLogger`/`RollingFileWriter` encountering an internal error
- **When** diagnostics are emitted to `os.Stderr`
- **Then** every diagnostic routes through `src/error_handler` as a canonical 8-column `TextSerializer` line with cached Hostname/PID: `WARNING` (`9`) for `AsyncSink.BufferOverflow`, transient reconnects, missing optional capabilities, and fallbacks; `ERROR` (`10`) for genuine I/O, rotation, flush, and close faults; `CRITICAL` (`11`) when both primary and emergency audit log files fail
- **And** at most 1 aggregated `#telegram` warning alert is dispatched per `dropAlertInterval` (default `60s`, verified by `TestLoggerResilience_ThrottledTelegramDropAlert`)

## 🛠️ Technical Constraints
- **Mechanical Audit Gate**: `FLEXIBLE_LOGGER_ENV_OR_FALLBACK_LEAK` in `08-Squad-Agent/src/auditing/compliance/infra_rules.py` blocks prohibited env/fallback regressions across all non-test `.go` files in `flexible-logger`.
- **Verification**: Zone-1 `src/profiles/profiles_test.go`, `src/helpers/paths_test.go`, `src/error_handler/error_handler_test.go` + Zone-2 `sandbox-testing/02-Scenarios/go/logger_resilience_and_alerts_test.go` and `flexible_logger_dropin_test.go`.

---
*Back-link: [[06-Microservices/Flexible-Logger-Hub]]*
