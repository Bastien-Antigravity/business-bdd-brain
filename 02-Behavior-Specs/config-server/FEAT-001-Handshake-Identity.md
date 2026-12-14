---
microservice: config-server
type: note
status: active
tags:
- '#service/config-server'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# FEAT-001: Mutual Identity Handshake

*Back-link: [[config-server/README|⬅️ config-server]]*
---

# Feature: Handshake & Identity Verification

## 🎯 Business Intent
- **User Story**: As a security officer, I want the config-server to verify the identity of every microservice that connects so that unauthorized processes cannot listen to our sensitive configuration updates.
- **Problem Solved**: Prevents "Shadow Services" from spoofing or snooping on the configuration fleet.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Successful Connection Handshake
- **Given** a microservice "order-service" advertising its inbound address
- **When** it opens a TCP/mTLS connection to the Config Server (`auto-hello` dual-mode listener)
- **Then** `safe-socket` performs the `tcp-hello` (same-machine) or `tls-hello` (remote mTLS) identity handshake (`HelloMsg`)
- **And** the server extracts `FromName()` and `FromAddress()` (falling back to `RemoteAddr()`), logs the session at `LOGON` level, and registers `name-endpoint` in the `listeners` broadcast pool

### Scenario 2: Rejected Identity (Invalid Format)
- **Given** a connection attempt
- **When** the client sends a malformed identity frame, fails mTLS CN/SAN binding, or lacks a handshake identity
- **Then** the Config Server must immediately close the socket
- **And** it must NOT allow any further requests from that connection
- **And** it must log an error/security warning

### Scenario 3: Identity Collision & Multi-Instance Support
- **Given** a service "engine-1" is already connected from endpoint `A`
- **When** another replica connects with a distinct endpoint `B` (or reconnects from the same endpoint `A`)
- **Then** distinct `name-endpoint` keys receive independent broadcast mailboxes
- **And** a reconnect with an identical `name-endpoint` replaces and closes the stale mailbox safely via `listenersLock` and pointer-equality checks on disconnect

## 🛠️ Technical Constraints
- **Protocol**: MUST use `safe-socket` dual-mode `auto-hello` (`tcp-hello` / `tls-hello`) with 4-byte length-prefixed framing (`ReadMessage()`).
- **Observability**: Client connection and disconnection events MUST log at canonical `LOGON` and `LOGOUT` levels.
