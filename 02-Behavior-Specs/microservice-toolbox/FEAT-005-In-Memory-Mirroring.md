---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-005
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: In-Memory Configuration Mirroring & Explicit C ABI v1 Lookups

## 🎯 Business Intent
- **User Story**: As a Python, Rust, or C++ developer, I want high-frequency configuration reads to resolve from a synchronized in-memory mirror while retaining explicit C ABI v1 `Lookup(section, key)` semantics and live callback updates.
- **Problem Solved**: Eliminates per-read FFI marshaling overhead while preserving atomic remote deletion semantics and distinguishing missing keys from bridge errors.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Atomic Initial Sync & Preserved `local:` Namespace
- **Given** a Python, Rust, or C++17 microservice booting via `AppConfig`
- **When** `libdistconf` initializes and triggers `SyncFromBridge` (`DistConf_GetFullConfig`)
- **Then** the wrapper atomically replaces remote/static keys in its native in-memory map (purging deleted remote keys)
- **And** non-shared `local:` overrides loaded from local YAML are preserved intact

### Scenario 2: Live Remote Broadcast Synchronization
- **Given** an active service with callbacks registered via `OnLiveConfUpdate` / `OnRegistryUpdate`
- **When** `config-server` broadcasts a `BROADCAST_SYNC` update to `libdistconf`
- **Then** the C ABI bridge invokes the registered callbacks and refreshes the native mirror immediately
- **And** destroying `AppConfig` / `~DistConfig()` unregisters callback entries cleanly without leaks

### Scenario 3: Explicit `Lookup(section, key)` Missing-Key vs. Error Disambiguation
- **Given** an initialized `AppConfig` backed by `libdistconf` C ABI v1
- **When** `Lookup(section, key)` queries a key that does not exist
- **Then** the wrapper inspects `DistConf_GetLastErrorCode() == DISTCONF_ERR_KEY_NOT_FOUND (3)` and returns absent (`("", false)` / `None` / `Ok(None)` / `std::nullopt`) without raising an error
- **When** the handle is invalid or closed
- **Then** `Lookup` surfaces the FFI error explicitly

## 🛠️ Technical Constraints
- **Single-Runtime Safety (Python)**: When `unilog.lib_loader` is already loaded in-process and exports DistConf symbols, `load_libdistconf()` reuses that handle to prevent macOS/Linux dual Go runtime TLS collisions.
- **Zero Silent Service Name Fallback**: `GetServiceName()` / `get_service_name()` returns `""` when `common.name` is unset (never `"unknown-service"`).

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
