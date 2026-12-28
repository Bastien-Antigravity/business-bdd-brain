---
microservice: flexible-logger
type: behavior-spec
feature_id: FEAT-008
status: active
tags:
- '#service/flexible-logger'
- '#domain/observability'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Drop-In Engine Separation of Concerns & Foundation Parity

## 🎯 Business Intent
- **User Story**: As a systems architect, I want `flexible-logger` to plug directly into `safe-socket`, `distributed-config`, `microservice-toolbox`, and `universal-logger` with zero adapters, zero circular dependencies, strict separation of responsibilities, and verified anti-recursion when shipping logs over `safe-socket` itself.
- **Problem Solved**: Prevents mixed concerns between Tier-2 `flexible-logger`, `universal-logger`, and `microservice-toolbox` while guaranteeing seamless drop-in logger replacement across the entire ecosystem.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Zero-Adapter Drop-In Parity & Strict Metadata/Lifecycle SoC
- **Given** a real `flexible-logger` `*engine.LogEngine` or `*profiles.NotifLoggerWrapper`
- **When** injected directly into `safe-socket`, `distributed-config`, and `microservice-toolbox` (`AppConfig`, `conn_manager`, `lifecycle`)
- **Then** all types satisfy `safesocket.Logger`, `distributed_config.Logger`, and `toolbox_logger.Logger` at compile time with zero adapters
- **And** `flexible-logger` intentionally omits `AddMetadata`/`SetMetadata` (owned strictly by `universal-logger`) while foundation consumers never call `Close()` on the caller-owned logger

### Scenario 2: Dual-Mode Caller Attribution & Literal-`%` Safety
- **Given** a direct `flexible-logger` engine (`CallerSkip = 0`) and a `universal-logger` `UniLog` wrapping `flexible-logger` (`SetCallerSkip(2)` with `AddMetadata("mission_id", "RC-007")`)
- **When** both emit 0-arg messages containing literal `%` characters
- **Then** both preserve literal `%` verbatim without `%!(NOVERB)` corruption, attribute exact caller `Filename`/`LineNumber`/`FunctionName`, and only `UniLog` appends `[meta: mission_id=RC-007]`

### Scenario 3: End-to-End Failover, Independent Cap'n Proto Alerts & Anti-Recursion
- **Given** an `AppConfig`-bound `flexible-logger` streaming Cap'n Proto `LoggerMsg` frames over `safe-socket` and injected back into `AppConfig` and an application `conn_manager`
- **When** the application exchanges 100 framed payloads + 100 `AppConfig` reads, then `log-server-1` shuts down and `LiveConfig` updates `log_server` to `log-server-2`
- **Then** total pre-failover log frames remain `< 40` (zero hot-path recursion), `flexible-logger` migrates automatically to `log-server-2`, `RemoteNotifier` delivers an independent packed SSoT `NotifierMsg` alert to `notif-server`, and the local file persists inside `local.<svc>.log_dir`

## 🛠️ Technical Constraints
- **Go Package DAG**: `flexible-logger` imports only cycle-free `microservice-toolbox/go/pkg/{config,conn_manager,connectivity,logger,schemas,utils}` (never `bootstrap` or `universal-logger`).
- **Verification**: Zone-2 `sandbox-testing/02-Scenarios/go/flexible_logger_dropin_test.go` (`TestFlexibleLoggerDropIn_FoundationSoCCallerParityAndLifecycleIsolation` & `TestFlexibleLoggerDropIn_LiveEndpointFailoverCapnpAlertsAndAntiRecursion`).

---
*Back-link: [[06-Microservices/Flexible-Logger-Hub]]*
