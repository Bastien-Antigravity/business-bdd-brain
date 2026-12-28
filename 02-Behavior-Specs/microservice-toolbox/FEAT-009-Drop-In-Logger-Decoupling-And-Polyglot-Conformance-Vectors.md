---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-009
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Pure 11-Level Drop-In Logger Decoupling, Caller Metadata & Conformance Vectors

## 🎯 Business Intent
- **User Story**: As a systems engineer, I want any canonical 11-level ecosystem logger (`flexible-logger`, `universal-logger`, `safe-socket`, `distributed-config`, or a custom test double) to plug straight into `microservice-toolbox` with zero adapters, automatic call-site metadata across every language, and zero circular dependencies or recursive log amplification.
- **Problem Solved**: Decouples Tier-2 `microservice-toolbox` from concrete logging implementations while guaranteeing identical caller metadata and behavioral conformance across Go, Python, Rust, and C++17.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Bidirectional 11-Level Drop-In Parity & Lifecycle Non-Ownership
- **Given** a caller-owned `flexible-logger` `*engine.LogEngine` (no `AddMetadata`, no `Close` on `Logger` interface)
- **When** injected directly into `AppConfig`, `conn_manager`, `lifecycle`, `notification`, `teleremote`, and `spec.PublishSync`
- **Then** every module compiles with zero wrapper adapters, propagates live `SetLogger` swaps into `distributed-config` and `safe-socket`, and leaves the caller-owned logger alive after every toolbox module closes (`TestMicroserviceToolboxLoggerDropIn_MultiModuleMetadataAndLifecycleIsolation`)

### Scenario 2: Harmonized Automatic Caller Metadata Across All 4 Languages
- **Given** a log call issued via Go (`flexible-logger` `runtime.Caller`), Python (`microservice_toolbox.logger.UniLog` direct re-export of `unilog.facade.UniLog` via `sys._getframe(3)`), Rust (`#[track_caller]` on all 11 `trait Logger` & `UniLogger` methods), or C++17 (default `SourceLocation::Current()` + `UniLogAdapter`)
- **When** a log entry is emitted at any of the 11 canonical severity levels
- **Then** real call-site `file`, `line`, `func` (where supported), and `module` are populated automatically without intermediate wrapper frames

### Scenario 3: Network Sink Anti-Recursion & Shared Golden Conformance Vectors
- **Given** a `flexible-logger` async Cap'n Proto sink streaming over `conn_manager` / `safe-socket` into an in-process mock `log-server`, injected back into `AppConfig` and an application `conn_manager`
- **When** the application exchanges 100 framed payloads and executes 100 hot-path `AppConfig` reads (`TestMicroserviceToolboxLoggerDropIn_NetworkSinkAntiRecursion`)
- **Then** zero deadlocks occur and total emitted log frames remain strictly cold-path (`< 40` frames, zero hot-path amplification)
- **And** all 4 runtime SDKs pass `specs/ownership.yaml` and `specs/test-vectors/*.json` conformance suites

## 🛠️ Technical Constraints
- **Zero `STRICT_LOGGER` / Stdout Noise**: `EnsureSafeLogger(nil)` returns a zero-allocation silent `NoOpLogger` singleton across Go, Python, Rust, and C++17 (`TOOLBOX_ENV_OR_FALLBACK_LEAK` enforced mechanically by `./fleet.sh audit`).
- **Session Log Semantics**: `conn_manager`, `messaging` (NATS `MarkClosing` / `CloseGracefully`), and `teleremote` emit canonical `LOGON`/`LOGOUT` instead of false `ERROR`s on clean shutdown.

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
