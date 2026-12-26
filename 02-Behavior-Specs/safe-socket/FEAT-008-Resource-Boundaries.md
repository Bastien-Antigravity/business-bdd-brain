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
# Feature: Resource Boundaries & Hardening

## 🎯 Business Intent
- **User Story**: As a system administrator, I want to limit the memory and connection resources used by the library so that a single malicious or misconfigured peer cannot crash my entire server.
- **Problem Solved**: Prevents OOM (Out of Memory) attacks and File Descriptor exhaustion.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Maximum Message Size & Caller-Bounded Pre-Allocation Guards (OOM Protection)
- **Given** a `FramedTCPSocket` (`const MaxPayloadSize = 64 * 1024 * 1024`), `ShmTransport` (`BufferDataSize - 4` = `32 MB - 4B` max message), or `UdpSocket` / `ReliableConnection` (`65507 B` / `65490 B` datagram limits)
- **When** a peer sends a 4-byte TCP header indicating a payload `> 64 MB`
- **Then** `peekFrameHeader` rejects the message **before** allocating the payload slice, closes the connection immediately, and returns `ErrFrameTooLarge`
- **And** when callers with smaller fixed buffers (such as `cgo_bridge.Receive`) invoke `BoundedMessageReader.ReadMessageBounded(maxBytes)`, frames exceeding `maxBytes` are rejected before allocating the payload slice

### Scenario 2: Bounded UDP Session Table & RUDP Sliding Window Caps
- **Given** a `UdpListener` or `ReliableConnection` receiving high-volume or spoofed peer traffic
- **When** concurrent UDP peer sessions exceed `maxUDPSessions = 4096` or a per-session `64`-packet receive queue or `128`-slot `acceptChan` saturates
- **Then** `UdpListener` drops excess new sessions (incrementing atomic `DroppedSessions()`) or oldest queued packets (incrementing atomic `DroppedPackets()`) without blocking the demux loop, while the background session reaper reclaims idle sessions (respecting infinite-wait `readDeadlineNs == 0` mode)
- **And** `ReliableConnection` caps both unacknowledged in-flight outbound packets (backpressure via `windowCond.Wait()`, `15` retries × `150ms`) and out-of-order receive buffering to `rudpMaxWindow = 256`
- **Note (TCP/TLS `SocketServer`)**: `SocketServer` tracks active connections for deterministic `ShutdownTimeout` draining, but does **not** implement an in-library `MaxConnections` field (relying on OS/container file descriptor limits; in-library connection capping is `[PLANNED]` only if required).

### Scenario 3: Allocation Discipline (No `sync.Pool` Overclaim)
- **Given** a high-frequency SafeSocket connection (`safe-socket` does **not** use `sync.Pool`)
- **When** small framed messages (`<= 508` bytes, including 0-byte heartbeats) are written on `FramedTCPSocket`
- **Then** `FramedTCPSocket.Write` reuses its inline `smallWriteBuf [512]byte` under `writeMu` (`0 B/op, 0 allocs/op` verified by `BenchmarkFramedTCP_SmallFrameZeroAlloc`)
- **And** large cleartext TCP writes (including `AutoTLSListener` local plaintext connections via single-reader `NewFramedTCPSocketWithReader`) use `net.Buffers` (`writev`) scatter-gather I/O, `UdpSocket.ReadMessage()` and `ReliableConnection` each reuse a per-connection 64 KB `readScratch` slice under `readMu`, and `EnvelopedConnection` calls `DecapsulateSender` on the hot path to avoid per-datagram Cap'n Proto `HelloMsg` allocation

## 🛠️ Technical Constraints
- **Compile-Time Caps**: `MaxPayloadSize = 64MB` (TCP/TLS), `32MB - 4B` (SHM), `65507B` / `65490B` (UDP/RUDP), `maxUDPSessions = 4096`, `rudpMaxWindow = 256`, telemetry channel capacity `8192` (`defaultTelemetryQueueSize`, with `DroppedTelemetryEvents()` / `ProcessedTelemetryEvents()`).
- **Fail-Closed Framing**: Oversized TCP headers (`> MaxPayloadSize`), mid-header EOFs (`1..3` bytes), and incomplete TCP frame bodies immediately close the connection so stream boundaries can never desynchronize.
- **CGO Boundary Validation**: `cmd/libsafesocket` and `src/cgo_bridge` validate pointers, negative/oversized lengths (`<= MaxPayloadSize`), non-finite timeouts (`NaN`/`Inf`), and positive 31-bit socket handles before pointer conversion, use zero-copy `unsafe.Slice` on synchronous sends, and expose `SafeSocket_ReceiveAlloc` / `SafeSocket_FreeBuffer` (`SAFE_SOCKET_ABI_VERSION = 1`).
