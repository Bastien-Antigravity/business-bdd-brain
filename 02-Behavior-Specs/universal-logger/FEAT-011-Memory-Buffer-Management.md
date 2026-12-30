---
microservice: universal-logger
feature_id: FEAT-011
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
# Feature: FFI Memory & Buffer Management

## 🎯 Business Intent
- **User Story**: As a C++ developer, I want to receive strings from the Go library without causing memory leaks, so that my long-running application remains stable over time.
- **Problem Solved**: Defines a strict "Owner-to-User" protocol for memory passing between Go and other languages.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Returning Strings to C (Ownership)
- **Given** a Go function returning a `*C.char` (e.g., `DistConf_Get`)
- **When** the string is created using `C.CString()`
- **Then** the Go core MUST NOT attempt to free this memory automatically (to prevent Use-After-Free in the caller)
- **And** the caller (Python/C++/Rust) becomes the owner of this memory

### Scenario 2: Explicit Freeing (The Free Protocol)
- **Given** a pointer received from the Go library
- **When** the application has finished using the data
- **Then** it MUST call `DistConf_FreeString(ptr)` to return the memory to the Go allocator (via C.free)
- **And** failure to do so must be recorded as a critical leak in the developer logs

### Scenario 3: Large Buffer Safety
- **Given** a request for a large JSON configuration snapshot
- **When** the data exceeds the standard C-stack size
- **Then** the Go bridge must allocate the buffer on the heap
- **And** it must ensure the buffer is NULL-terminated before passing the pointer to the FFI boundary

## 🛠️ Technical Constraints
- **Library-Owned Deallocation**: Both `UniLog_FreeString` and `DistConf_FreeString` MUST be exported in `libunilog.h` and used exclusively (never consumer CRT `free()`) to release heap strings returned by `UniLog_Config_Get`, `DistConf_Get`, and Windows `PostMessageA` payloads; `DistConf_GetLastError` points to C11 `_Thread_local` static storage (`errors.c`) and MUST NOT be freed.
- **Caller-Owned Buffer Path**: `UniLog_Config_GetInto` eliminates C-heap allocations via exact `required`-size negotiation (`UNILOG_ERR_BUFFER_TOO_SMALL = 5`), superseding the removed unsafe `UniLog_Config_Get_Safe` static buffer.
