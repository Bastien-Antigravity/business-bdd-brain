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

### Scenario 1: `auto` / `auto-hello` Local vs. Remote Transport Resolution
- **Given** a client or server created with profile `auto-hello:<service-name>`
- **When** `factory.Create` resolves the target destination via `utils.GetMachineDetector().IsLocalAddress(address)`
- **Then** loopback and host-local addresses MUST resolve to `TransportFramedTCP` (`200ms` handshake timeout, zero TLS encryption overhead)
- **And** remote/routed addresses MUST resolve to `TransportTLS` (`500ms` handshake timeout) with full TCP socket optimizations applied (`TCP_NODELAY`, `SO_KEEPALIVE`, 4MB buffers via `underlyingTCPConn()`)
- **And** when `SocketConfig.ServiceAddress` is provided during `ProtocolHello`, `HelloMsg.FromAddress` MUST advertise `ServiceAddress` for dynamic peer discovery

### Scenario 2: Lock-Free Zero-Overhead WireTap Telemetry Toggle
- **Given** `safesocket.SetTelemetryEnabled(false)` (default production state)
- **When** a connection is accepted or opened
- **Then** `WrapConnectionWithTelemetry` returns the raw `TransportConnection` directly with zero wrapper allocation or atomic load on the hot I/O path
- **When** `safesocket.SetTelemetryEnabled(true)` and `safesocket.SetTelemetryHook(fn)` are active
- **Then** `TelemetryConnection` asynchronously dispatches `TelemetryEvent` records (`Connect`, `Accept`, `Read`, `Write`, `Disconnect`) over a bounded non-blocking channel without blocking socket I/O, tracking any overflow via `DroppedTelemetryEvents()` and draining cleanly on `FlushTelemetry(timeout)`

## 🛠️ Technical Constraints
- **Local vs. Remote Detection**: `utils.GetMachineDetector()` is the single source of truth for loopback/LAN locality.
- **Non-Blocking Telemetry**: Telemetry hook emission MUST never block `Read`, `ReadMessage`, or `Write`.
