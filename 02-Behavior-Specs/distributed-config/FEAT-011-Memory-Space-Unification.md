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
# Feature: Single-Library Handle Memoization & Process-Wide Consistency

## 🎯 Business Intent
- **User Story**: As a polyglot system architect, I want all modules in a non-Go process (Python, Rust, C++, VBA) that call `libdistconf` to load and reuse a single memoized `libdistconf` shared library instance so that configuration handles remain valid and consistent across callers without duplicate runtime initialization.
- **Problem Solved**: Prevents duplicate `dlopen` loads, `dlclose` crashes (ADR-002), and inconsistent handle tables within a process calling `libdistconf`.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Single Memoized `libdistconf` Instance
- **Given** a Python, Rust, or C++ process loading `libdistconf` across multiple components
- **When** components initialize or access handles through the memoized library loader (`LIB_CACHE` in Rust, module singleton in Python/C++)
- **Then** all calls resolve against the same `libdistconf` `FacadeStore` (`map[uintptr]*ConfigSession`)
- **And** updates applied to a session handle are immediately visible to any caller referencing that handle

### Scenario 2: Cross-Library Boundary (`libdistconf` vs. `libunilog` / `libnotif`)
- **Given** separate Go `-buildmode=c-shared` libraries (`libdistconf`, `libunilog`, `libnotif`) loaded into the same host process
- **When** a microservice initializes logging or notifications from `AppConfig`
- **Then** the host toolbox passes resolved configuration values explicitly across FFI boundaries rather than assuming two separate Go `c-shared` binaries share a Go heap or `FacadeStore`

## 🛠️ Technical Constraints
- **Package Integrity**: `src/cgo_bridge` MUST NOT contain `//export` statements; C exports live exclusively in `cmd/libdistconf/main.go`.
- **Static Loading Law (ADR-002)**: Once `libdistconf` is loaded into a process, it MUST remain memoized and MUST NOT be unloaded via `dlclose`.
