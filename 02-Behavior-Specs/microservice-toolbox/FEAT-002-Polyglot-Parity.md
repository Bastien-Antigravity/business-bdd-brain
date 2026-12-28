---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-002
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Polyglot Behavioral Parity & C ABI v1 Bridging

## 🎯 Business Intent
- **User Story**: As a polyglot platform engineer, I want Go, Python, Rust, C++17, and VBA services to share identical configuration resolution, RSA decryption, SafeSocket transport, and error semantics so that behavior never diverges by language.
- **Problem Solved**: Eliminates language-specific drift by anchoring core engines in Go and exposing version-checked C ABI v1 shared libraries (`libdistconf`, `libsafesocket`, `libnotif`, `libunilog`) validated by shared JSON golden vectors (`specs/test-vectors/*.json`).

## 🎬 Scenarios (Gherkin)

### Scenario 1: Consistent Configuration Loading & C ABI v1 Verification
- **Given** a YAML configuration with `${VAR:default}` expansion and staged `libdistconf` (`DISTCONF_ABI_VERSION = 1`)
- **When** the configuration is loaded in Go, Python, Rust, C++17, or VBA
- **Then** each SDK verifies `DistConf_GetABIVersion() == 1` on load and produces identical expanded values
- **And** `Lookup(section, key)` distinguishes missing keys (`DISTCONF_ERR_KEY_NOT_FOUND = 3`) from FFI or invalid-handle errors

### Scenario 2: Single Cryptographic Boundary for RSA Decryption
- **Given** an `ENC(...)` secret in YAML configuration
- **When** Python, Rust, C++17, or VBA calls `DecryptSecret` / `decrypt_secret`
- **Then** decryption executes inside the Go `libdistconf` core with raw errors surfaced via `DistConf_GetLastError`
- **And** CWD `./public.pem` discovery is disabled when `APP_ENV=production` or `profile=production`

### Scenario 3: Zero-Truncation SafeSocket FFI & `ADR-002` Static Loading
- **Given** a framed message larger than 64 KB exchanged over `libsafesocket` (`SAFESOCKET_ABI_VERSION = 1`)
- **When** Rust (`safesock_ffi.rs`) or C++17 (`SafeSocketBridge.hpp`) receives the frame
- **Then** the wrapper allocates dynamically via `SafeSocket_ReceiveAlloc` and releases the buffer via RAII `SafeSocket_FreeBuffer`
- **And** Go `c-shared` libraries are never unloaded via `dlclose()` (`ADR-002`)

## 🛠️ Technical Constraints
- **Core Engine**: Go is the authoritative reference; Python, Rust, C++17, and VBA bind to pinned `fleet-ffi.lock` SHAs.
- **Verification**: All 4 runtime SDKs execute `specs/test-vectors/*.json`, `integration/run_tests.sh` (`32/32`), and `integration/transport_echo_test.sh` (`4/4`).

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
