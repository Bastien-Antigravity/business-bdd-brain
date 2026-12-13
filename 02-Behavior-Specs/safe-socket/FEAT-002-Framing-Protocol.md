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
# Feature: 4-Byte Header Framing

## 🎯 Business Intent
- **User Story**: As a network architect, I want TCP streams to be framed with message boundaries so that the receiver doesn't have to deal with partial or merged packets.
- **Problem Solved**: Solves the "TCP Stream Fragmentation" problem by prepending every message with its length.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Sending a Framed Message (Serialized & Zero-Alloc Small Path)
- **Given** an established TCP or TLS connection using `FramedTCPSocket`
- **When** I send a payload (concurrent writes serialized via `writeMu`)
- **Then** the transport prefixes a 4-byte Big-Endian `uint32` payload length:
  - For payloads `<= 508` bytes (including 0-byte heartbeats), it formats header + payload into the inline `FramedTCPSocket.smallWriteBuf [512]byte` for a single write syscall with `0 B/op, 0 allocs/op`
  - For larger cleartext TCP payloads, it uses `net.Buffers` (`writev`) scatter-gather I/O; for larger TLS payloads, it coalesces into one TLS record write
- **And** if a write fails mid-frame, the transport closes the underlying `net.Conn` immediately to prevent downstream frame desynchronization

### Scenario 2: Receiving a Framed Message (Serialized Reads, Lossless `Peek(4)` & Fail-Closed Body)
- **Given** an incoming byte stream on a `FramedTCPSocket`
- **When** the receiver calls `Read`, `ReadMessage`, or `ReadMessageBounded(maxBytes)` (all serialized under `readMu` over the shared `*bufio.Reader`)
- **Then** `peekFrameHeader` inspects the 4-byte length prefix via `bufio.Reader.Peek(4)` without consuming bytes:
  - If a read timeout fires with `< 4` header bytes buffered, the partial header remains intact in `bufio.Reader` for the next call
  - If EOF occurs after `1..3` header bytes have arrived, the socket closes immediately and returns `io.ErrUnexpectedEOF`
- **And** once 4 valid header bytes pass size checks (`<= MaxPayloadSize` and `<= maxBytes` if bounded), the transport calls `Discard(4)` and performs `io.ReadFull` for the exact payload length `N`
- **And** if `io.ReadFull` fails mid-body (timeout, EOF, or reset after header consumption), the transport closes `net.Conn` immediately so unread body bytes can never be misparsed as the next frame header

### Scenario 3: Oversized or Malformed Header (Pre-Allocation OOM Protection)
- **Given** a stream where the 4-byte header indicates a length exceeding `MaxPayloadSize` (64 MB) or a caller-supplied `ReadMessageBounded(maxBytes)` limit
- **When** the receiver peeks the header
- **Then** it rejects the frame **before** allocating the payload slice
- **And** on `> MaxPayloadSize`, it closes the connection immediately and returns `ErrFrameTooLarge`

## 🛠️ Technical Constraints
- **Endianness**: MUST use Big-Endian (Network Byte Order) for the 4-byte `uint32` length header.
- **Header Size**: Fixed at 4 bytes (`0x00000000` is reserved for unilateral heartbeat frames and consumed transparently).
- **Max Payload**: Compile-time constant `MaxPayloadSize = 64 * 1024 * 1024` (64 MB); callers needing tighter per-read limits (such as `cgo_bridge.Receive`) use the optional `BoundedMessageReader.ReadMessageBounded(maxBytes)` interface before allocation.
- **Concurrency Contract**: Concurrent `Read`/`ReadMessage`/`ReadMessageBounded` calls are serialized (`readMu`); concurrent `Write` calls are serialized (`writeMu`); full-duplex `Read + Write` and `Close + Read` operate concurrently without deadlocking.
