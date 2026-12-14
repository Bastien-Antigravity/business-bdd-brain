---
microservice: config-server
type: note
status: active
tags:
- '#service/config-server'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# Feature: Configuration Persistence & Recovery

## 🎯 Business Intent
- **User Story**: As a system administrator, I want the Config Server to save its state to disk so that if the server crashes or restarts, all the settings are restored and the fleet doesn't revert to old or default values.
- **Problem Solved**: Prevents "State Reset" disasters during infrastructure maintenance.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Asynchronous Debounced Save vs. Synchronous Commit
- **Given** a successful configuration update (`PUT_SYNC` / `DELETE_SYNC` / `SetConfig`)
- **When** the in-memory `Store` state is swapped
- **Then** the server returns `ACK` confirming **in-memory** acceptance and marks the server `dirty` via `TriggerSave()`
- **And** the background `persistenceWorker` flushes dirty state + `__store_version__` every **1 second** via atomic write-to-temp + `Sync()` + `os.Rename` + directory `Sync()` (`SaveWithVersion`), re-marking `dirty` on transient errors
- **And** administrative `PersistConfig` calls and graceful `lifecycle.Manager` shutdown commit synchronously to disk via `SaveSync()` / `SaveWithVersion()`

### Scenario 2: Restore on Startup
- **Given** an existing `config_store.json` file (versioned `__store_data__`/`__store_version__` envelope or legacy flat JSON)
- **When** the Config Server starts up
- **Then** `pm.LoadWithVersion()` reads the file and restores both data and monotonic version into `Store` (merged with `AppConfig` static baseline capabilities) before accepting client connections

### Scenario 3: Corrupted or Unreadable Store Handling
- **Given** a corrupted or unreadable `config_store.json`
- **When** the server starts
- **Then** it must NOT crash
- **And** it logs a `WARNING` (`Failed to load config persistence: ...`) and falls back to an empty dynamic `Store` merged with the static `AppConfig` baseline

## 🛠️ Technical Constraints
- **File Format**: Pretty-printed JSON (`__store_version__` + `__store_data__` envelope when `version > 0`; backward-compatible with legacy flat JSON).
- **Atomicity**: MUST use `os.CreateTemp`, explicit `tmpFile.Sync()`, atomic `os.Rename`, and parent directory `Sync()` (`src/store/persistence.go`).
