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
# Feature: Connection Establishment

## 🎯 Business Intent
- **User Story**: As a microservice developer, I want to establish a reliable connection to a peer using a simple string-based profile so that I don't have to manually configure low-level socket parameters.
- **Problem Solved**: Standardizes how services connect, ensuring identities are exchanged and transports are correctly selected based on environmental needs.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Successful TCP Client Connection with Identity
- **Given** a target address `"127.0.0.1:8080"` and a profile string `"tcp-hello:my-service"`
- **When** I call `CreateClient` / `CreateClientWithConfig` (or legacy `Create` / `CreateWithConfig` / `CreateHybrid`) with these parameters
- **Then** the factory parses the base profile as `"tcp-hello"` and the identity as `"my-service"`
- **And** it returns a `ClientSocket` (or `ServerSocket` via `CreateServer` / `CreateServerWithConfig`) backed by `TransportFramedTCP` with `ProtocolHello`
- **And** on `Open()`, the connection performs a Cap'n Proto `HelloMsg` handshake exchanging `"my-service"` as `FromName`

### Scenario 2: SHM Transport Selection
- **Given** a target address `"/tmp/my-socket.shm"` and a profile string `"shm-hello:my-service"`
- **When** I call `CreateClient` / `CreateServer` (or `Create`)
- **Then** the library instantiates a Shared Memory transport (`TransportSHM`) using a `1024B` 128-byte cache-line-aligned header + two 32 MB bidirectional ring buffers
- **And** it uses `0600` default file permissions (`SocketConfig.ShmPerm`), exclusive atomic `StatusConnecting` ownership claiming (`ErrShmBusy`), monotonic `OffsetSessionGen` session tracking, and adaptive spin-sleep backoff (`runtime.Gosched()` -> `5µs`..`1ms`)

### Scenario 3: Missing Identity Fallback (Silent Generic Assignment)
- **Given** a profile string `"tcp-hello"` (no `:identity` suffix)
- **When** I call `CreateClient`, `CreateServer`, or `Create`
- **Then** `factory.createProfile` splits the profile, finds an empty identity, and silently assigns a role/transport generic name (`"TcpClient-Generic"`, `"TcpServer-Generic"`, `"TlsClient-Generic"`, `"UdpSocket-Generic"`, or `"ShmSocket-Generic"`) without emitting a warning log

### Scenario 4: Cold-Path Configuration Validation (Fail-Fast)
- **Given** a `SocketConfig` with an unrecognized `TLSMode` (outside `""`, `"auto"`, `"remote_only"`, `"strict"`, `"required"`, `"disabled"`) or `RequireVerifiedIdentity: true` on an unsupported profile (`udp*`, `shm*`, or non-`hello` profiles)
- **When** the factory constructs the client or server socket
- **Then** creation fails fast immediately with `ErrInvalidTLSMode` or a configuration validation error before dialing or binding any port

## 🛠️ Technical Constraints
- **Architecture**: Role-segregated constructors (`CreateClient` / `CreateClientWithConfig`, `CreateServer` / `CreateServerWithConfig`) plus backward-compatible `Create` / `CreateWithConfig` / `CreateHybrid` delegate transport/profile construction to `src/factory`.
- **Syntax**: Profiles follow `<base-profile>[:<identity>]`. Supported base profiles: `tcp`, `tcp-hello`, `tls`, `tls-hello`, `auto`, `auto-hello`, `udp`, `udp-hello`, `udp-reliable`, `shm`, `shm-hello`.
- **Protocols**: Supported protocols are `ProtocolNone`, `ProtocolHello`, and `ProtocolReliable`.
