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
# Feature: Broadcast Propagation (Push Updates)

## 🎯 Business Intent
- **User Story**: As a developer, I want my service to automatically receive new configuration values as soon as they change on the server, so that I can react to feature flags or secret rotations without restarting my service.
- **Problem Solved**: Eliminates "Configuration Lag" and the need for expensive polling.

## 🎬 Scenarios (Gherkin)

### Scenario 1: State Propagation
- **Given** 10 microservices connected to the Config Server
- **When** a configuration key `market_open` is changed via `PUT_SYNC`, REST, gRPC, or Telegram
- **Then** the Config Server dereferences its atomic `listeners` map under `broadcastMu`
- **And** it pushes a `BROADCAST_SYNC` delta message stamped with `Version` and `server_epoch` (no `request_id`) into every client's 64-slot non-blocking mailbox

### Scenario 2: Handling Disconnected or Slow Clients
- **Given** a client that disconnected or has a transiently saturated 64-slot mailbox
- **When** a broadcast or direct response occurs
- **Then** disconnected clients (`<-mailbox.done`) are skipped and removed cleanly without ever closing `mailbox.send`
- **And** on **broadcast** overflow, the server marks `needsRefresh = true` to elevate the next broadcast to `FULL_REFRESH` without dropping the connection; on **direct-response** mailbox overflow under `broadcastMu`, the server calls `mailbox.Close()` so the client reconnects cleanly with a fresh `GET_SYNC` snapshot

### Scenario 3: Partial vs Full Propagation & Registry Discovery
- **Given** a non-deletion key update versus a deletion (`DELETE_SYNC` / `"__DELETED__"`) or registry shift
- **When** broadcasting
- **Then** standard updates send `BROADCAST_SYNC` deltas, deletions send authoritative `FULL_REFRESH` snapshots so clients purge removed keys cleanly, and connection changes send debounced `BROADCAST_REGISTRY` maps

## 🛠️ Technical Constraints
- **Concurrency**: Broadcasts and direct-response enqueues MUST be non-blocking under `broadcastMu` so a slow client never stalls other clients.
- **Protocol**: Uses Protobuf `ConfigMsg` commands `BROADCAST_SYNC`, `FULL_REFRESH`, and `BROADCAST_REGISTRY` stamped with `Version` and `server_epoch`.
