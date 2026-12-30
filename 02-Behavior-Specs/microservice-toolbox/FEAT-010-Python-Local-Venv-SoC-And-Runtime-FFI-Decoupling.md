---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-010
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: 2-Stage Python `.venv` Bootstrap SoC & C++ Pure Runtime `dlopen` FFI Decoupling

## 🎯 Business Intent
- **User Story**: As a microservice developer running Python or C++17 services locally, in CI, or in containers, I want Python `.venv` process bootstrapping cleanly decoupled from runtime SDK initialization and C++17 `AppConfig` decoupled from link-time CGO shared libraries so services start deterministically without duplicate bootstrap side effects or build-time FFI linker failures.
- **Problem Solved**: Prevents duplicate `.pth`/directory scans and `PATH` pollution when Python entrypoints call both `bootstrap_microservice` and `init_microservice`, guarantees fail-fast local `.venv` enforcement, and allows header-only C++17 consumers to compile without link-time `libdistconf` binaries.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Idempotent Stage-1 Python `.venv` Bootstrap & Fail-Fast Isolation
- **Given** a Python microservice entrypoint calling `bootstrap_microservice(__file__, app_name="my-svc")`
- **When** `<repo>/.venv` is absent
- **Then** the process fails fast with exit code `1` and an actionable `make setup` diagnostic on `stderr`
- **When** the process runs outside `<repo>/.venv` and `<repo>/.venv` exists
- **Then** `bootstrap_microservice` clears `PYTHONPATH`, aligns `LIBUNILOG_PATH`/`LIBDISTCONF_PATH`, and re-execs into `<repo>/.venv` (verifying `sys.prefix` with loop guard `_BASTIEN_VENV_REEXEC`)
- **When** `bootstrap_microservice` is invoked again in the same active `.venv` process (directly or via `init_microservice`)
- **Then** it returns immediately without re-scanning workspace directories, rewriting `_bastien_workspace.pth`, or duplicating `.venv/bin` on `PATH`

### Scenario 2: Stage-2 Python Runtime Initialization (`init_microservice`)
- **Given** a Python service calling `init_microservice("my-svc", file_path=__file__)`
- **When** initialization runs
- **Then** Stage 1 (`bootstrap_microservice`) runs first, followed by `libunilog` verification, dynamic `CONFIG_PROFILE`/`DOCKER_ENV`/`LOGGER_PROFILE`/`LOG_LEVEL` resolution, `AppConfig` loading, `UniLog` initialization, mission trace binding, and `WireTap` configuration
- **And** legacy env override `APP_LOGGER_PROFILE` is not honored (canonical `LOGGER_PROFILE` only)

### Scenario 3: C++17 Pure Runtime `dlopen` / `LoadLibraryA` Decoupling
- **Given** a C++17 target including `microservice_toolbox/config/AppConfig.hpp` or `DistConf.hpp`
- **When** the target compiles and links via CMake without linking `libdistconf`
- **Then** compilation and linking succeed with zero link-time dependency on `libdistconf` (`otool -L` / `ldd` shows no `libdistconf` entry on pure header-only targets like `test_version` and `test_contracts_c`)
- **And** runtime `DistConfig` dynamically resolves `libdistconf` via `LIBDISTCONF_PATH` / `~/.bastien/lib` / workspace candidates, verifies `DISTCONF_ABI_VERSION == 1`, and fails fast with a clear error if absent or ABI-mismatched

## 🛠️ Technical Constraints
- **Lock-Free Hot Paths**: C++ `AppConfig::resolveCLIOverrideAddr` inspects immutable `cli_override_target_` without locking `data_mutex_`, and `ManagedConnection::LoadSocket()` uses `std::atomic_load(&socket_)`.
- **Verification**: Verified by `python/tests/test_bootstrap_workspace.py`, CMake/CTest `7/7`, and `ADR-008`.

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
