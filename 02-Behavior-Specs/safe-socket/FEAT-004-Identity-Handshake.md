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
# Feature: Identity Handshake (Hello Protocol)

## 🎯 Business Intent
- **User Story**: As a network operator, I want every connection to explicitly identify its origin (host, name, IP) so that I can perform service discovery and security auditing.
- **Problem Solved**: Replaces anonymous TCP connections with "Self-Identifying" sessions using a standardized handshake.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Peer Identity Exchange (Handshake)
- **Given** a TCP client and server both configured with the `hello` protocol
- **When** the client connects
- **Then** the client must send a `HelloMsg` serialized with Cap'n Proto
- **And** the message must contain the client's `AppName`, `Hostname`, and `LocalAddress`
- **And** the server must block the `Accept()` call until the `HelloMsg` is successfully received and parsed

### Scenario 2: Stateless Identity (UDP Envelope)
- **Given** a UDP connection using the `hello` protocol
- **When** a payload is sent
- **Then** the library must wrap the payload in a `PacketEnvelope`
- **And** it must include the `SenderID` in every packet to satisfy the stateless requirement
- **And** the receiver must decapsulate the envelope and reconstruct a partial `HelloMsg` for the application

### Scenario 3: Two-Phase Handshake Timeout Isolation (Slow-Loris Protection)
- **Given** a `tcp-hello` or `tls-hello` server configured with a long post-handshake runtime `Deadline` (e.g. `10m` local / `3m` Docker) and a tight `HandshakeTimeout` (`200ms` local / `500ms` remote / `100ms` SHM)
- **When** an inbound client opens a connection and stalls (sends 0 bytes without closing or sends an incomplete/corrupt `HelloMsg` frame)
- **Then** `SocketServer.Accept()` MUST keep `HandshakeTimeout` active on the raw transport during `proto.WaitInitiation(conn)`
- **And** it MUST abort and close the connection immediately once `HandshakeTimeout` expires (or immediately on corrupt bytes), forcing the client to reconnect without stalling `Accept()` for the 10-minute runtime `IdleTimeout`
- **And** ONLY after `proto.WaitInitiation(conn)` succeeds MUST `SocketServer.Accept()` call `conn.SetIdleTimeout(idleTimeout)` to upgrade the session to the long-lived post-handshake `IdleTimeout`

### Scenario 4: 0-Byte Probe Resilience
- **Given** a `tcp-hello` server listening on a bound port
- **When** an external probe (e.g. health check or port scanner) connects and immediately closes without sending any bytes (`io.EOF` / `io.ErrUnexpectedEOF`)
- **Then** `SocketServer.Accept()` logs at `DEBUG`, closes the transient socket, and continues waiting for valid peers

## 🛠️ Technical Constraints
- **Serialization**: MUST use **Cap'n Proto** for `HelloMsg` and `PacketEnvelope`.
- **Payload Extraction**: `GetIdentity()` helper must be able to peel through `TelemetryConnection`, `HeartbeatConnection`, `HandshakeConnection`, or `EnvelopedConnection` to retrieve the peer's metadata.
- **Fields**: Mandatory fields in `HelloMsg`: `FromName`, `FromHost`, `FromAddress`.
- **No Truncation**: `WaitInitiation(conn)` reads the exact frame via `conn.ReadMessage()` rather than a fixed-size buffer.
