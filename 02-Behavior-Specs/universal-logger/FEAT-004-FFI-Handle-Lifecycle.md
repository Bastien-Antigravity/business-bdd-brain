---
microservice: universal-logger
feature_id: FEAT-004
type: behavior-spec
status: active
tags:
- '#service/universal-logger'
- '#domain/observability'
- '#layer/library'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: FFI Session Handle Lifecycle (RAII)

## 🎯 Business Intent
- **User Story**: As a C++ or Rust developer, I want my logger session to be automatically cleaned up when the object goes out of scope so that I don't have to remember to call `Close()` and avoid memory leaks.
- **Problem Solved**: Centralizes resource management and prevents "Ghost Sessions" in the Go core.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Automatic Release on Drop (Rust/C++)
- **Given** a `UniLog` object in Rust or a C++17 RAII wrapper
- **When** the object goes out of scope or is explicitly dropped
- **Then** the wrapper must clear its cached atomic `level_ptr` FIRST and then invoke `UniLog_Close(handle)`
- **And** the Go core must remove the session from `facadeSessions`, drain all in-flight atomic calls and callback goroutines (`closeAndWait` + `pumpWg.Wait`), release its refcounted `configLease`, and free `levelSlot` last

### Scenario 2: Handle Map Concurrency
- **Given** multiple threads in Python creating and destroying loggers simultaneously
- **When** handles are generated and deleted
- **Then** the `cgo_bridge` MUST use a thread-safe map to manage the `uintptr -> Session` mapping
- **And** it must ensure that a handle ID is never reused until it has been fully released

### Scenario 3: Zombie Handle Protection
- **Given** an application that attempts to use a handle that has already been closed
- **When** an FFI call is made (e.g. `Log(handle, ...)` )
- **Then** the bridge must detect the missing handle
- **And** it must return a specific "Invalid Handle" error code
- **And** it must NOT crash the process

## 🛠️ Technical Constraints
- **Uniqueness**: Handles MUST be unique for the lifetime of the process.
- **Cleanup**: The `Close` operation must be idempotent (safe to call multiple times).
