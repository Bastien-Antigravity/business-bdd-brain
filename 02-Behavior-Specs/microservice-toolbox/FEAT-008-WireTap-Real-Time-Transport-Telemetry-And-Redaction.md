---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-008
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: WireTap Real-Time Transport Telemetry & Zero-Regex Redaction Fast-Path

## 🎯 Business Intent
- **User Story**: As a platform operator, I want real-time inter-service traffic observability across SafeSocket, gRPC, NATS, and HTTP with zero overhead when disabled, bounded memory under cardinality spikes, and automatic credential redaction.
- **Problem Solved**: Provides live topology and per-channel telemetry to `web-interface` without slowing down latency-sensitive trading/messaging hot paths or leaking credentials in payload summaries.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Default Disabled (`false`), Bounded Boot Discovery Window & Zero-Alloc Fast-Off
- **Given** a freshly initialized process in Go, Python, Rust, or C++17 before `ConfigureFromConfig` or `SetEnabled(true)` is called
- **When** `IsEnabled()` is checked or `RecordEvent` / disabled gRPC interceptors execute
- **Then** `IsEnabled()` returns `false`
- **And** disabled calls return immediately via a single relaxed atomic load (`0.59–1.58 ns/op, 0 B/op` disabled gRPC interceptor; `5.06–11.05 ns/op, 0 B/op` disabled `RecordEvent` in Go)
- **When** `ConfigureFromConfig` runs on a non-hub microservice with `wiretap_enabled` false or omitted
- **Then** WireTap opens a bounded startup discovery window governed strictly by `local.wiretap_startup_window_ms` (default `6000ms`; `0` disables; malformed values emit a `WARNING` and keep default; `web_interface` stays strictly disabled) and closes automatically in the 2s background reporter with zero hot-path clock checks

### Scenario 2: Zero-Regex ASCII Pre-Scan & Credential Redaction
- **Given** a payload summary passed to `SanitizePayloadSummary` across Go, Python, Rust, or C++17
- **When** the payload contains no secret triggers (`ENC(`, `bearer`, or `:`/`=` paired with credential keywords)
- **Then** regex engines are skipped completely (`0 allocs/op` in Go) and UTF-8 truncation caps length strictly at `256` bytes (`...`)
- **When** the payload contains `ENC(...)`, `Bearer <tok>`, or `password=` / `secret=` / `api_key=` / `token=` / `authorization:`
- **Then** every secret value is replaced with `ENC([REDACTED])` / `Bearer [REDACTED]` / `[REDACTED]`

### Scenario 3: Bounded Cardinality, Multi-Instance Identity, Monotonic `seq` & Deterministic Reporter Shutdown
- **Given** multiple service instances reporting to `web-interface` (`/api/v1/system/wiretap/ingest`)
- **When** edges and channels are recorded and aggregated (`specs/test-vectors/wiretap_aggregation.json`)
- **Then** logical `service_id` and per-process `instance_id` (`<service>@<host>:<pid>:<boot_nonce>`) are preserved, out-of-order reports with lower monotonic `seq` are ignored, and `MaxEdges = 512`, `MaxChannelsPerEdge = 128` (`_overflow`), and `MaxReporters = 256` oldest-eviction are enforced
- **And** background ingest push failures emit 60s-throttled `WARNING`s (with suppressed count) and update `ReporterHealth`
- **And** `Shutdown()` / `shutdown_reporter()` / `ShutdownReporter()` wakes and joins the background reporter deterministically without leaking threads or goroutines

## 🛠️ Technical Constraints
- **TLS CA Purity**: Rust WireTap HTTPS loads CA certificates strictly from `AppConfig` (`get_local_tls_config("web_interface")` / `local.tls`), never from `BASTIEN_TLS_CA_FILE` or `BASTIEN_TLS_DIR`.
- **Benchmarks**: Verified reproducibly via `GOWORK=off go test -bench=. -benchmem -run=^$ ./go/pkg/wiretap` (`257.5–675.0 ns/op, 0 B/op, 0 allocs/op` enabled steady-state fast-path).

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
