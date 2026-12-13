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

### Scenario 1: `auto` / `auto-hello` Dual-Mode Resolution & Fail-Closed TLS Downgrade Policy
- **Given** a client or server created with profile `auto` or `auto-hello:<service-name>`
- **When** `factory` validates `SocketConfig.TLSMode` via `utils.ValidateTLSMode`
- **Then** only `""` (defaults to `"auto"`), `"auto"`, `"remote_only"`, `"strict"`, `"required"`, and `"disabled"` are accepted; any unknown value fails fast immediately with `ErrInvalidTLSMode`
- **When** a client dials via `auto` / `auto-hello`
- **Then** loopback and host-local addresses (`utils.GetMachineDetector().IsLocalAddress(address)`) resolve to cleartext `TransportFramedTCP` (`200ms` handshake timeout) unless `TLSMode` is `"strict"` / `"required"`, while remote/routed addresses resolve to `TransportTLS` (`500ms` handshake timeout) with `TCP_NODELAY`, `SO_KEEPALIVE`, and 4 MB buffers via `underlyingTCPConn()`
- **And** in `TLSMode == "auto"`, if TLS cert/CA files do not exist on disk, plaintext fallback is permitted **strictly for local machine addresses**; non-local dials fail closed with `ErrTLSCredentialsRequired` whenever `TLSMode != "disabled"`
- **When** a server listens via `auto` / `auto-hello` (`TransportAutoTLS` / `AutoTLSListener`)
- **Then** the server peeks the first wire byte (`0x16` TLS ClientHello vs. cleartext framed TCP) on a single port, degrades missing credentials in `"auto"` mode to **local-only plaintext** (closing non-local plaintext connections with `ErrTLSCredentialsRequired` whenever `TLSMode != "disabled"`), and fails fast at startup on partial/corrupt PEM files, `"strict"`/`"required"` missing credentials, or `VerifyClient: true` with an empty `CAFile`
- **And** when `SocketConfig.ServiceAddress` is provided during `ProtocolHello`, `HelloMsg.FromAddress` advertises `ServiceAddress` for dynamic peer discovery

### Scenario 2: Lock-Free Zero-Overhead WireTap Telemetry Toggle, Lazy Worker & Barrier Flush
- **Given** `safesocket.SetTelemetryEnabled(false)` (default production state)
- **When** the package initializes or a connection is opened/accepted
- **Then** zero telemetry background goroutines are started at package `init()` (lazy start on first `SetTelemetryEnabled(true)` or `SetTelemetryHook(nonNil)`), and `WrapConnectionWithTelemetry` returns the raw `TransportConnection` directly with zero wrapper allocation on the hot I/O path
- **When** `safesocket.SetTelemetryEnabled(true)` and `safesocket.SetTelemetryHook(fn)` are active
- **Then** `TelemetryConnection` asynchronously dispatches `TelemetryEvent` records (`Connect`, `Accept`, `Read`, `Write`, `Disconnect`) over a bounded non-blocking channel (`1024`) to a single serial worker without blocking socket I/O, tracking processed and dropped events via atomic `ProcessedTelemetryEvents()` and `DroppedTelemetryEvents()`
- **And** `FlushTelemetry(timeout)` enqueues a synchronous barrier event acknowledged by the worker after all preceding callbacks have completed execution (respecting `timeout`)

## 🛠️ Technical Constraints
- **Local vs. Remote Detection**: `utils.GetMachineDetector()` is the single source of truth for loopback/LAN locality on both client dials and `AutoTLSListener.Accept()`.
- **Fail-Closed Policy**: Unknown `TLSMode` values return `ErrInvalidTLSMode`; non-local plaintext without TLS credentials returns `ErrTLSCredentialsRequired` unless `TLSMode == "disabled"`.
- **Non-Blocking Telemetry**: Telemetry hook emission MUST never block `Read`, `ReadMessage`, `ReadMessageBounded`, or `Write`; callbacks execute serially in the lazy background worker.
