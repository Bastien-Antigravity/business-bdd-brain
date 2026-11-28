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
# Feature: SafeSocket Connection Lifecycle

## Context
SafeSocket provides a polyglot length-prefixed TCP/TLS, UDP, and Shared Memory (SHM) transport layer with role-segregated facades (`ClientSocket` via `CreateClient` / `CreateClientWithConfig`, `ServerSocket` via `CreateServer` / `CreateServerWithConfig`, plus legacy `Create`), client-driven unilateral heartbeat liveness, and deterministic shutdown draining. This spec defines the expected behavior for establishing, maintaining, and terminating SafeSocket connections.

## Behavior

### Scenario: Successful connection establishment
- **Given** a SafeSocket server is listening via `ServerSocket` (`CreateServer`)
- **When** a client initiates a connection via `ClientSocket` (`CreateClient`)
- **Then** the server should accept the connection after validating any configured `HelloMsg` handshake under the strict `HandshakeTimeout`
- **And** the server should upgrade the accepted connection to its post-handshake runtime `IdleTimeout`
- **And** the client's unilateral heartbeat mechanism should be activated at `IdleTimeout / 2.5` (while the server defaults to `HeartbeatInterval = 0`)

### Scenario: Client-driven unilateral heartbeat keeps connection alive
- **Given** an active SafeSocket connection exists
- **When** the client's heartbeat interval (`IdleTimeout / 2.5`) elapses
- **Then** the client should send a 0-length heartbeat frame
- **And** the server transport (`FramedTCPSocket.Read` / `ReadMessage`, `UdpSocket`, `ShmTransport`) should transparently consume the 0-length frame, refresh its read deadline, and remain active
- **And** the server MUST NOT spawn outbound heartbeat tickers unless explicitly configured with `HeartbeatInterval > 0`, preventing traffic storms and buffer stalls on write-only producer streams (e.g. `log-server`)

### Scenario: Zombie connection detection
- **Given** an active SafeSocket connection exists
- **When** the client fails to respond to heartbeat pings within the timeout threshold
- **Then** the server should mark the connection as a zombie
- **And** the server should terminate the connection
- **And** the server should log the disconnection event

### Scenario: Graceful shutdown
- **Given** an active SafeSocket connection exists
- **When** the client sends a shutdown signal
- **Then** the server should flush any pending messages
- **And** the server should close the connection cleanly

## Edge Cases
- What happens when the network is partitioned mid-heartbeat?
- What happens when multiple clients connect simultaneously?
- What happens when the server runs out of file descriptors?
