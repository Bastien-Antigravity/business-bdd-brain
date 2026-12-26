---
microservice: safe-socket
type: note
status: active
tags:
- '#service/safe-socket'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# Feature: Polyglot C ABI v1 & Three-State Write Semantics

## 🎯 Business Intent
- **User Story**: As a Python, Rust, C++, or VBA developer in the Bastien-Antigravity fleet, I want a stable, memory-safe, zero-copy-send C ABI (`libsafesocket`) with unambiguous write delivery reporting and dynamic frame receiving so foreign-language services achieve Go-native parity without silent duplicate replays or fixed-buffer truncation.
- **Problem Solved**: Eliminates per-call FFI heap copies on synchronous sends, per-call `dlsym` overhead in Rust, arbitrary 4 KB receive truncation, and ambiguous partial-write error handling across language boundaries.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Versioned C ABI v1 & Handle Integrity
- **Given** a foreign-language SDK (`Python`, `Rust`, `C++`, `VBA`) loading `libsafesocket` (`.dylib` / `.so` / `.dll`)
- **When** the SDK queries `SafeSocket_GetABIVersion()` and registers new sockets or accepted connections
- **Then** `SafeSocket_GetABIVersion()` returns `SAFE_SOCKET_ABI_VERSION = 1`
- **And** `cgo_bridge` issues strictly positive 31-bit integer handles via `atomic.Uint32` masked with `& 0x7fffffff` (never wrapping to `0` or `-1`)
- **And** all exported CGO functions pin the OS thread (`runtime.LockOSThread()`) across the call so thread-local errors retrieved via `SafeSocket_GetSocketError()` and freed via `SafeSocket_FreeString()` remain isolated across concurrent threads

### Scenario 2: Zero-Copy Synchronous Send & Three-State Write Delivery Semantics (`SafeSocket_SendEx`)
- **Given** an open C ABI socket handle and a caller-owned byte buffer `(data, length)` where `0 <= length <= MaxPayloadSize` (`64 MB`)
- **When** the caller invokes `SafeSocket_Send` or `SafeSocket_SendEx(handle, data, length, &outWritten, &outStatus)`
- **Then** `cmd/libsafesocket` views the caller buffer zero-copy via `unsafe.Slice((*byte)(unsafe.Pointer(data)), int(length))` (never retaining the slice past return)
- **And** `SafeSocket_SendEx` classifies the exact wire outcome via `outStatus`:
  - `WriteStatusOK (0)`: Entire frame accepted by the transport (`return 0`, `outWritten = len(data)`).
  - `WriteStatusNotSent (1)`: Zero wire bytes left the process before error (`return -1`, `outWritten = 0`) — safe for `conn_manager` to reconnect and retry without duplicate delivery.
  - `WriteStatusDeliveryUnknown (2)`: At least one wire byte was written before failure (`return -1`, `outWritten = wireBytes`) — unsafe to blindly replay; caller must reconcile or fail fast.

### Scenario 3: Dynamic Receive Allocation Default (`SafeSocket_ReceiveAlloc` / `SafeSocket_FreeBuffer`)
- **Given** an open Python, Rust, or C++ SDK socket receiving a frame larger than 4 KB (e.g., 256 KB Cap'n Proto batch)
- **When** the caller calls `receive()` / `receive(0)` (default `max_length = 0`) or `receive_alloc()`
- **Then** the SDK calls `SafeSocket_ReceiveAlloc(handle, &outPtr)`, copies the exact frame length into a native language buffer (`bytes` / `Vec<u8>` / `std::vector<uint8_t>`), and deterministically frees `outPtr` via `SafeSocket_FreeBuffer(outPtr)` (guarded by `try/finally` in Python, RAII drop in Rust, and `detail::BufferGuard` in C++)
- **And** when an explicit `max_length > 0` is requested, the SDK calls header-bounded `SafeSocket_Receive(handle, buf, max_length)` which rejects oversized frames before allocating the Go payload slice

### Scenario 4: Explicit TLS Config & WireTap Toggle Across Polyglot Boundaries
- **Given** a Python, Rust, or C++ caller constructing a socket with `SocketConfig` (`cert_file`, `key_file`, `ca_file`, `tls_mode`, `verify_client`)
- **When** the SDK creates the socket
- **Then** it invokes `SafeSocket_CreateWithTLS(...)` passing explicit config strings (zero `BASTIEN_TLS_*` env reads inside `safe-socket`), and exposes `SafeSocket_SetTelemetryEnabled(0|1)` for runtime WireTap toggling
- **And** the Rust SDK resolves all `libsafesocket` symbols once at library load into a cached `LoadedLibrary` table (`libloading 0.9`, zero per-call `dlsym`), while Python resolves `HAS_*` capability flags once at cold import and supports both `import safesocket` and `from safesocket import safesocket`

## 🛠️ Technical Constraints
- **Exported C ABI v1 Symbols (`cmd/libsafesocket/main.go`)**: `SafeSocket_GetABIVersion`, `SafeSocket_FreeString`, `SafeSocket_FreeBuffer`, `SafeSocket_GetSocketError`, `SafeSocket_Create`, `SafeSocket_CreateExtended`, `SafeSocket_CreateWithTLS`, `SafeSocket_SetTelemetryEnabled`, `SafeSocket_Open`, `SafeSocket_Close`, `SafeSocket_Send`, `SafeSocket_SendEx`, `SafeSocket_Receive`, `SafeSocket_ReceiveAlloc`, `SafeSocket_Listen`, `SafeSocket_Accept`, `SafeSocket_SetIdleTimeout`, `SafeSocket_SetDeadline`.
- **Self-Contained Header**: `safesock/libsafesocket/libsafesocket.h` inlines C error helper prototypes with `#ifdef __cplusplus extern "C"` guards and zero relative source `#include` paths, verified by `make verify-abi`.
- **SDK Deduplication**: Client and server connections share `_SafeSocketHandleBase` (Python), `SocketHandle` (Rust), and `detail::SocketHandleBase` (C++).
- **Architectural Reference**: [[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI]].
