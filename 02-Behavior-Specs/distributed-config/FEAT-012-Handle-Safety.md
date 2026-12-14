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
# Feature: Handle Safety & Lifecycle

## 🎯 Business Intent
- **User Story**: As a FFI developer, I want to interact with the Go configuration engine using simple integers (handles) so that I don't have to manage complex Go pointers which are unsafe to pass through the C boundary.
- **Problem Solved**: Prevents memory corruption and crashes caused by Go's Garbage Collector moving pointers that are being held by C/Rust/Python.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Validating an Existing Handle
- **Given** a handle `42` returned by a previous `New()` call
- **When** the application calls a configuration method (e.g. `Get`)
- **Then** the bridge must check if `42` exists in the `FacadeStore`
- **And** it must only proceed if the handle is valid and the session is active

### Scenario 2: Handling Invalid or Expired Handles
- **Given** an arbitrary handle `999` (which does not exist)
- **When** the application calls a configuration method
- **Then** the bridge must return an error or a default value (e.g. empty string)
- **And** it must NOT crash the process

### Scenario 3: Proper Resource Release & Non-Blocking Drain
- **Given** an active configuration session with concurrent in-flight FFI calls
- **When** the application calls `DistConf_Close(handle)`
- **Then** the bridge must remove the entry from `FacadeStore` under `FacadeMu`, set the atomic closing bit on `ConfigSession.state`, cancel active network activity via `Config.Close()`, and wait on `session.drained` without holding `FacadeMu`
- **And** once all active session borrowers call `ReleaseSession`, `Close` completes deterministically so the Go Garbage Collector can reclaim the configuration instance without blocking unrelated handles

## 🛠️ Technical Constraints
- **Type**: Handles MUST be represented as `uintptr` (`uintptr_t` in C) and never expose raw Go pointers across CGO.
- **Concurrency**: `FacadeStore` lookup/insert/delete uses `FacadeMu sync.RWMutex` briefly, while active session borrows and close draining use lock-free atomic reference counting (`ConfigSession.state atomic.Int64` + `drained chan struct{}`) so network I/O never holds `FacadeMu`.
