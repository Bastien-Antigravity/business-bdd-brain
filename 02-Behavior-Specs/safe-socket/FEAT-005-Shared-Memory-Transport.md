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
# Feature: Shared Memory (SHM) Transport

## 🎯 Business Intent
- **User Story**: As a high-frequency trading developer, I want two processes on the same machine to communicate with sub-microsecond latency so that network overhead doesn't slow down the signal chain.
- **Problem Solved**: Provides an ultra-low-latency IPC mechanism that bypasses the kernel's network stack.

## 🎬 Scenarios (Gherkin)

### Scenario 1: SHM Buffer Initialization, Permissions & Exclusive Ownership Claim
- **Given** an address pointing to a backing file path (e.g., `"/tmp/safe.shm"`)
- **When** the SHM server (`ListenShm`) and client (`ConnectShm`) initialize the transport
- **Then** the file is created with `0600` default permissions (`DefaultShmFileMode`, overridable via `SocketConfig.ShmPerm`), sized to `67,109,888` bytes (`1024B` 128-byte cache-line-aligned header + two 32 MB directional ring buffers, 64-byte slot alignment, `16 MB` max message), and `mmap`ped into process address space
- **And** before resetting ring indices, `ConnectShm` atomically transitions status to `StatusConnecting` (claiming exclusive ownership and rejecting concurrent live clients with `ErrShmBusy` while reclaiming crashed dead-PID or stale-activity sessions)
- **And** each new attach increments the monotonic 64-bit `OffsetSessionGen` (`offset 656`) and transitions status to `StatusConnected` so both sides validate session continuity

### Scenario 2: Lock-Free Ring Messaging & Adaptive Spin-Sleep Backoff
- **Given** an established SHM ring buffer session with matching `sessionGen`
- **When** the sender writes a message
- **Then** it writes a 64-byte-aligned slot (4-byte length prefix + payload + padding) and atomically advances the ring's `Head` pointer
- **And** the receiver detects pointer updates using an **adaptive spin-sleep backoff** (`2000` hardware pauses -> `200` `runtime.Gosched()` yields -> progressive `5µs`, `50µs`, `250µs`, `1ms` sleeps) while verifying session generation consistency (`io.EOF` on mismatch), peer PID liveness, and explicit deadlines
- **And** `ReadMessageBounded(maxBytes)` rejects oversized frames before allocating the return slice

### Scenario 3: Cleanup on Exit & Crash Reclamation
- **Given** an active SHM connection
- **When** `ShmTransport.Close()` is called
- **Then** it transitions ring status to `StatusClosed` / `StatusListening`, `munmap`s the memory region, and closes the file descriptor
- **And** it intentionally preserves (does **not** `os.Remove`) the `.shm` backing file so an active `ShmListener` can accept subsequent client re-attachments cleanly
- **And** if a client process crashes without calling `Close()`, a subsequent client or server checks OS PID liveness (`syscall.Kill(pid, 0)`) and `LastActive` timestamps to reclaim the zombie slot safely

## 🛠️ Technical Constraints
- **Memory Layout & Synchronization**: `1024B` header (128-byte cache-line-aligned atomic fields including `OffsetSessionGen` at byte `656`) + two 32 MB ring buffers (`64B` slot alignment, `16 MB` max payload); atomic head/tail pointers with adaptive spin-sleep waiting.
- **Latency Threshold**: Heartbeats default to disabled on SHM (`Deadline = 0` infinite wait via `ResolveHybridTimeouts`), and if a deadline is manually set `< 50ms`, heartbeats remain disabled.
- **Security**: Backing `.shm` files default to `0600` (`DefaultShmFileMode`), configurable via `SocketConfig.ShmPerm` when group-sharing is explicitly required.
