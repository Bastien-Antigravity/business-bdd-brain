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
# Feature: Auto-Hello Transport Resolution & WireTap Telemetry

## 🎯 Business Intent
- **User Story**: As a fleet engineer, I want `auto` / `auto-hello` sockets to automatically choose cleartext framed TCP on loopback/host-local hops and TLS over network hops, while allowing non-blocking real-time WireTap telemetry when toggled dynamically.
- **Problem Solved**: Removes hardcoded TLS vs. TCP switches across service deployments and enables zero-overhead passive traffic inspection.

## 🎬 Scenarios (Gherkin)

### Scenario 1: `auto` / `auto-hello` Dual-Mode Resolution, Pure `SocketConfig` TLS & Direct `writev`
- **Given** a client or server created with profile `auto` or `auto-hello:<service-name>`
- **When** `factory` validates `SocketConfig.TLSMode` via `utils.ValidateTLSMode`
- **Then** only `""` (defaults to `"auto"`), `"auto"`, `"remote_only"`, `"local_plaintext"` (normalized to `"remote_only"`), `"strict"`, `"required"`, and `"disabled"` are accepted; any unknown value fails fast immediately with `ErrInvalidTLSMode`
- **And** all TLS file paths (`CertFile`, `KeyFile`, `CAFile`) and `TLSMode` MUST come explicitly from `SocketConfig` (or `SafeSocket_CreateWithTLS` across the C ABI) with zero `BASTIEN_TLS_*` env reads and zero hardcoded `/etc/bastien/tls` fallbacks (`SAFE_SOCKET_ENV_LEAK` compliance gate)
- **When** a client dials via `auto` / `auto-hello`
- **Then** loopback and host-local addresses (`utils.GetMachineDetector().IsLocalAddress(address)` — skipping DNS lookup for raw IP literals) resolve to cleartext `TransportFramedTCP` (`200ms` handshake timeout) unless `TLSMode` is `"strict"` / `"required"`, while remote/routed addresses resolve to `TransportTLS` (`500ms` handshake timeout) with `TCP_NODELAY`, dynamic `SO_KEEPALIVE` (`30s` local / `15s` Docker), and 4 MB buffers via `underlyingTCPConn()`
- **And** in `TLSMode == "auto"`, if TLS cert/CA files do not exist on disk, plaintext fallback is permitted **strictly for local machine addresses**; non-local dials fail closed with `ErrTLSCredentialsRequired` whenever `TLSMode != "disabled"`
- **When** a server listens via `auto` / `auto-hello` (`TransportAutoTLS` / `AutoTLSListener`)
- **Then** the server peeks the first wire byte (`0x16` TLS ClientHello vs. cleartext framed TCP) on a single port, passes `(rawConn, br)` directly into `NewFramedTCPSocketWithReader` on the local plaintext path so raw `*net.TCPConn` is preserved for zero-copy `writev(2)` (and unwraps `*peekedNetConn` under `*tls.Conn` on the TLS path), degrades missing credentials in `"auto"` mode to **local-only plaintext** (closing non-local plaintext connections with `ErrTLSCredentialsRequired` whenever `TLSMode != "disabled"`), and fails fast at startup on partial/corrupt PEM files, `"strict"`/`"required"` missing credentials, or `VerifyClient: true` with an empty `CAFile`
- **And** when `SocketConfig.ServiceAddress` is provided during `ProtocolHello`, `HelloMsg.FromAddress` advertises `ServiceAddress` for dynamic peer discovery

### Scenario 2: Lock-Free Zero-Overhead WireTap Telemetry Toggle, Pure Tier-0 Channels & Barrier Flush
- **Given** `safesocket.SetTelemetryEnabled(false)` (default production state)
- **When** the package initializes or a connection is opened/accepted
- **Then** zero telemetry background goroutines are started at package `init()` (lazy start on first `SetTelemetryEnabled(true)` or `SetTelemetryHook(nonNil)`), and `WrapConnectionWithTelemetry` returns the raw `TransportConnection` directly with zero wrapper allocation on the hot I/O path
- **When** `safesocket.SetTelemetryEnabled(true)` and `safesocket.SetTelemetryHook(fn)` are active
- **Then** `TelemetryConnection` asynchronously dispatches UTC-timestamped (`time.Now().UTC()`) `TelemetryEvent` records (`Connect`, `Accept`, `Read`, `Write`, `Disconnect`) tagged strictly with pure Tier-0 channels (`safesocket:lifecycle`, `safesocket:heartbeat`, `safesocket:frame`) over a bounded non-blocking channel (`8192` capacity) to a single serial worker without blocking socket I/O, tracking processed and dropped events via atomic `ProcessedTelemetryEvents()` and `DroppedTelemetryEvents()`
- **And** `FlushTelemetry(timeout)` enqueues a synchronous barrier event acknowledged by the worker after all preceding callbacks have completed execution (respecting `timeout`)

## 🛠️ Technical Constraints
- **Pure `SocketConfig` Injection**: `safe-socket` NEVER reads `BASTIEN_TLS_*` env vars or `/etc/bastien/tls` defaults; callers (e.g., `microservice-toolbox/conn_manager`) populate `SocketConfig` explicitly.
- **Local vs. Remote Detection**: `utils.GetMachineDetector()` (with 30s-TTL cached `Hostname()` and IP-literal DNS bypass) is the single source of truth for loopback/LAN locality on both client dials and `AutoTLSListener.Accept()`.
- **Fail-Closed Policy**: Unknown `TLSMode` values return `ErrInvalidTLSMode`; non-local plaintext without TLS credentials returns `ErrTLSCredentialsRequired` unless `TLSMode == "disabled"`.
- **Non-Blocking Pure Tier-0 Telemetry**: Telemetry hook emission MUST never block `Read`, `ReadMessage`, `ReadMessageBounded`, or `Write`; timestamps are strictly UTC and channel labels contain zero upper-tier domain names (`SYNC_CONFIG`, `LOG_BATCH`).
