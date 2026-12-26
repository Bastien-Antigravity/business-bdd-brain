---
microservice: distributed-config
type: note
status: active
tags:
- '#service/distributed-config'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# Feature: Configuration File Discovery

## 🎯 Business Intent
- **User Story**: As a DevOps engineer, I want microservices to resolve their YAML configuration deterministically from explicit environment overrides (`CONFIG_PATH`, `SHARED_CONFIG_PATH`) or repository/binary locality without guessing ambiguous legacy subdirectories.
- **Problem Solved**: Eliminates silent wrong-file loading and "File Not Found" drift across standalone binaries, `go run`, Docker containers, and Zone-1 CI tests.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Explicit Environment Overrides (`CONFIG_PATH` & `SHARED_CONFIG_PATH`)
- **Given** `CONFIG_PATH` is set to a specific file path (or a directory containing `<profile>.yaml` or `standalone.yaml`)
- **When** `ResolveConfigPath(targetName)` executes
- **Then** `CONFIG_PATH` takes highest precedence; if `CONFIG_PATH` names a missing file, `LoadConfigFromFile` / `LoadConfigFromFileOptional` MUST fail fast immediately without falling back to any other path
- **And** if `CONFIG_PATH` is unset and `SHARED_CONFIG_PATH` is set, it resolves the file directly or searches `<SHARED_CONFIG_PATH>/<profile>.yaml` followed by `<SHARED_CONFIG_PATH>/standalone.yaml`

### Scenario 2: Direct YAML Target
- **Given** `targetName` ends with `.yaml` or `.yml` and exists directly on disk
- **When** `ResolveConfigPath(targetName)` executes with no explicit env override
- **Then** it returns that direct YAML path immediately

### Scenario 3: 4-Level Locality & Project-Root Search (`collectSearchDirs`)
- **Given** no explicit env override and a profile name (e.g., `"standalone"`, `"test"`, `"staging"`, `"production"`)
- **When** `ResolveConfigPath(profile)` searches local directories
- **Then** it builds a deduplicated search directory list from:
  1. Executable directory (or caller source directory when running under `go run`), walking up to **4 ancestor levels** when inside a repository marker (`.git`, `go.mod`, `Cargo.toml`, `pyproject.toml`)
  2. Current Working Directory (CWD), walking up to **4 ancestor levels** when inside a repository marker
- **And** for each candidate directory it checks:
  1. `<dir>/<profile>.yaml`
  2. `<dir>/standalone.yaml` (fallback seed when `<profile> != "standalone"`)
- **And** if none exists, it returns `<baseDir>/<profile>.yaml` (or `<baseDir>/config.yaml` when `targetName == ""`)

### Scenario 4: Fail-Fast vs Optional Profile Load (Zero Auto-Skeleton)
- **Given** the resolved path does not exist on disk
- **When** a profile with `RequireFile: true` (`standalone`, `test`) loads via `LoadConfigFromFile`
- **Then** the loader fails fast with an explicit error and NEVER auto-creates a skeleton YAML file
- **And** when an Environment-First cloud profile (`production`, `staging`, `RequireFile: false`) loads via `LoadConfigFromFileOptional` without explicit `CONFIG_PATH`, it proceeds using environment variables (`CF_IP`/`CF_PORT`, `LS_IP`/`LS_PORT`) and `config-server` sync

## 🛠️ Technical Constraints
- **Implementation**: `src/loader/path_resolver.go` (`ResolveConfigPath`, `collectSearchDirs`) and `src/loader/loader.go` (`LoadConfigFromFile`, `LoadConfigFromFileOptional`).
- **Logging**: Logs the resolved YAML path at `INFO` level through `cfg.GetLogger()`.
