---
microservice: universal-logger
feature_id: FEAT-005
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
# Feature: Async Language Integration (Python asyncio)

## 🎯 Business Intent
- **User Story**: As a Python developer, I want to use `async/await` for my logging and configuration updates so that my application remains responsive during network I/O.
- **Problem Solved**: Bridges the gap between Go's multi-threaded concurrency and Python's single-threaded `asyncio` event loop.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Non-Blocking Log Submission
- **Given** an active `asyncio` event loop in Python
- **When** the `await log.info("...")` is called
- **Then** the Python wrapper should submit the message to the Go bridge
- **And** it must return control to the event loop immediately while Go handles the network delivery in the background

### Scenario 2: Async Configuration Updates
- **Given** a Python service waiting for a configuration change
- **When** the Go core receives an update from the Config Server
- **Then** it must trigger a callback that is safely scheduled on the Python `asyncio` loop
- **And** the application must be able to `await` the next configuration change event

### Scenario 3: Thread Safety (GIL Management)
- **Given** a Go background thread triggering a callback in Python
- **When** the callback is executed
- **Then** the `cgo_bridge` must ensure it correctly acquires the Python **Global Interpreter Lock (GIL)** before executing any Python code
- **And** it must release the GIL immediately after to prevent blocking the main Python loop

## 🛠️ Technical Constraints
- **Library & Zero-CGO Gate**: Python wrapper uses `ctypes` (`unilog/lib_loader.py`), short-circuits suppressed `async_*` logs via `_level_ptr[0]` before scheduling onto the executor, and tracks async listeners in a `weakref.WeakSet` supporting `async with` / `aclose()`.
- **AsyncIO**: Uses `loop.call_soon_threadsafe` for thread-safe Go-to-Python event loop scheduling.
