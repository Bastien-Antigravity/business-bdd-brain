---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-006
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Service Bootstrap, Explicit `ConfigMode` & CLI Shadow Flags

## 🎯 Business Intent
- **User Story**: As a microservice developer, I want a single fail-fast bootstrap call (`BootstrapService` / `init_microservice`) with explicit configuration authority modes (`LOCAL_ONLY`, `REMOTE_OPTIONAL`, `REMOTE_REQUIRED`) and clean CLI flag coexistence so every service boots deterministically with its version, logger, and WireTap wired automatically.
- **Problem Solved**: Eliminates duplicated startup boilerplate, silent offline degradation ambiguity, and stdlib `flag` vs. toolbox `pflag` parsing conflicts.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Single-Call Cold-Path Bootstrap
- **Given** a Go service calling `BootstrapService("my-svc", ...)` or a Python service calling `init_microservice("my-svc")`
- **When** the service starts with a valid `AppConfig` and `VERSION.txt`
- **Then** the bootstrapper fails fast if `serviceName` is empty or `VERSION.txt` is missing
- **And** it loads `AppConfig`, initializes `UniLog`, propagates `appConfig.SetLogger(uniLog)` into `distributed-config`, and configures `WireTap` from `AppConfig`
- **And** container detection inspects `DOCKER_ENV == "true"` exclusively (never `CONTAINER`)

### Scenario 2: Explicit `ConfigMode` & Observable `ConfigStatus`
- **Given** `--config_mode` (or `CONFIG_MODE` / `local.config_mode`) set to `LOCAL_ONLY`, `REMOTE_OPTIONAL`, or `REMOTE_REQUIRED`
- **When** `AppConfig` finishes loading against an offline `config-server`
- **Then** `LOCAL_ONLY` boots with `RemoteSyncState = DISABLED`
- **And** `REMOTE_OPTIONAL` boots with `RemoteSyncState = DEGRADED`
- **And** `REMOTE_REQUIRED` fails fast with an explicit error (verified by `specs/test-vectors/config_modes.json`)
- **And** Go `AppConfig.Status()` reads `ConfigStatus` lock-free via `atomic.Pointer[ConfigStatus]` (`0 B/op, 0 allocs/op`) and retired legacy env toggles (`BASTIEN_ALLOW_NATIVE_CONFIG_FALLBACK`, `BASTIEN_REQUIRE_FFI_CONFIG`, `APP_LOGGER_PROFILE`) are no longer consulted

### Scenario 3: Go Typed Stdlib `flag.CommandLine` Read-Only Shadowing
- **Given** a Go service that declares stdlib `flag.CommandLine` flags (bool, int, string, duration, or custom `flag.Value`) and calls `flag.Parse()` before `BootstrapService`
- **When** `ParseCLIArgsE` parses `os.Args`
- **Then** pre-parsed stdlib flags are mirrored as read-only typed shadow flags preserving defaults and 1-char shorthands without mutating caller values, while rejecting unknown flags or type collisions fail-fast

## 🛠️ Technical Constraints
- **Python `init_microservice`**: Passes `input_args=None` (using `parse_known_args`) so live process CLI flags (`--profile`, `--conf`, `--log_level`, `--config_mode`) are respected at runtime while tests remain isolated.
- **Versioning**: `AppConfig.GetVersion()` / `get_version()` reads strictly from `VERSION.txt` with zero runtime env overrides.

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
