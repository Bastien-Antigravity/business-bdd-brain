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
- '#domain/observability'
---
# Feature: Drop-In Logger Propagation & Reconnect Observability

## 🎯 Business Intent
- **User Story**: As an ecosystem architect, I want `distributed-config` (Tier 1) to accept any Bastien-Antigravity logger (`flexible-logger`, `universal-logger`, `microservice-toolbox/logger`, `safe-socket.Logger`, or a custom test recorder) via `NewEWithLogger` or runtime `SetLogger` without importing upper-tier logging crates, propagate that live logger transparently down to its internal `safe-socket` client, preserve caller-owned logger lifecycles on `Close()`, and throttle offline reconnect logs cleanly.
- **Problem Solved**: Eliminates `STRICT_LOGGER` hidden environment coupling, prevents circular dependencies between Tier-1 config and Tier-2 network-backed loggers, eliminates reconnect log storms during `config-server` outages, and guarantees zero hot-path logging recursion.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Canonical 11-Level Non-Owning Drop-In Logger (`distributed_config.Logger`)
- **Given** a caller supplying any logger implementing the 11 active canonical Printf-style methods (`Debug`, `Stream`, `Info`, `Logon`, `Logout`, `Trade`, `Schedule`, `Report`, `Warning`, `Error`, `Critical`)
- **When** the caller initializes via `distributed_config.NewEWithLogger(profile, logger)` (or `microservice-toolbox` `LoadConfigWithLogger`) or swaps dynamically at runtime via `cfg.SetLogger(logger)`
- **Then** `distributed_config.Logger` (`src/utils/logger.go`, aliased at root `distributed_config.go`) accepts `flexible-logger`, `universal-logger`, `microservice-toolbox/logger`, and `safe-socket.Logger` at compile time with zero wrapper adapters
- **And** `EnsureSafeLogger(nil)` returns a package-level zero-alloc `defaultNoOpLogger` singleton without inspecting any `STRICT_LOGGER` environment variable
- **And** closing `distributed-config` (`cfg.Close()`) NEVER closes the caller-owned logger (because `Logger` intentionally omits `Close()`)

### Scenario 2: Live Propagation into `safe-socket` via `configLoggerProxy`
- **Given** an active `distributed-config` client connected to `config-server` via `safe-socket` (`auto-hello:<service>`)
- **When** `cfg.SetLogger(newLogger)` swaps the active logger atomically at runtime (`atomic.Pointer[utils.Logger]`)
- **Then** `configLoggerProxy{cfg}` inside `src/network/client.go` routes subsequent `safe-socket` cold-path lifecycle events (reconnects, mTLS warnings, disconnect `LOGOUT`) directly to `newLogger` without recreating the TCP socket

### Scenario 3: Canonical Lifecycle Levels & 30-Second Reconnect Warning Throttling
- **Given** a `distributed-config` `network.Client` running `Watch()`
- **When** the client establishes a connection, loses it unexpectedly, or retries repeatedly during a sustained `config-server` outage
- **Then** connection establishment logs at `LOGON`, unexpected connection loss logs at `LOGOUT`, initial and 30-second rate-limited reconnect failures log at `WARNING` (`reconnectWarnInterval = 30s`), and intermediate retry ticks log at `DEBUG` — preventing `INFO`/`ERROR` log storms

### Scenario 4: Anti-Recursion Guarantee for Network Log Sinks Configured via `distributed-config`
- **Given** an application that boots `distributed-config`, resolves `log_server` via `cfg.GetAddress("log_server")`, builds a `flexible-logger` streaming packed Cap'n Proto `LoggerMsg` frames over `safe-socket`, and injects that logger back into `cfg.SetLogger(appFlexLogger)` (mirroring `BootstrapService`)
- **When** the application executes `SetWithOutcome`, receives `BROADCAST_SYNC`, and runs 100 hot-path `cfg.Get()` / `cfg.GetAddress()` / `cfg.GetVersion()` reads
- **Then** cold-path lifecycle/mutation logs ship cleanly as valid packed Cap'n Proto `LoggerMsg` frames while steady-state reads emit **zero** logs, preventing recursive log amplification or deadlocks (verified end-to-end by Zone-2 scenario `TestDistributedConfigLoggerDropIn_CrossDependencyAndNetworkSinkAntiRecursion` in `sandbox-testing/02-Scenarios/go/distributed_config_logger_dropin_test.go`)

## 🛠️ Technical Constraints
- **Zero Upper-Tier Imports**: `distributed-config` (Tier 1) MUST NEVER import `flexible-logger`, `universal-logger`, or `microservice-toolbox`.
- **Canonical 11 Active Levels Only**: Strictly `Debug`, `Stream`, `Info`, `Logon`, `Logout`, `Trade`, `Schedule`, `Report`, `Warning`, `Error`, `Critical` (no `Warn`, `Fatal`, `Panic`, `Trace`, or `Close()`).
- **Zero `STRICT_LOGGER` & Zero `"127.0.0.1"` Fallbacks**: Enforced mechanically by `DISTCONF_ENV_OR_FALLBACK_LEAK` in `./fleet.sh audit`.
- **Verification**: Zone-1 tests (`src/utils/logger_test.go`, `src/facade/config_facade_test.go`, `src/network/network_resilience_test.go`) + Zone-2 drop-in & Cap'n Proto anti-recursion scenarios (`sandbox-testing/02-Scenarios/go/distributed_config_logger_dropin_test.go`).
