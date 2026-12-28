---
microservice: flexible-logger
type: behavior-spec
feature_id: FEAT-006
status: active
tags:
- '#service/flexible-logger'
- '#domain/observability'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Wire & Text Serialization (SSoT Cap'n Proto, Single-Alloc Text, JSONL)

## 🎯 Business Intent
- **User Story**: As a systems performance engineer, I want logs serialized with minimal CPU and memory overhead while guaranteeing byte-level parity across Rust `log-server`, Go `watchdog-agent`, and container log collectors.
- **Problem Solved**: Eliminates schema drift and serializer GC pressure on high-throughput logging pipelines.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Canonical SSoT Cap'n Proto Binary Packing (`CapnpSerializer`)
- **Given** a `LogEntry` with any of the 12 canonical levels (`0..11`)
- **When** `CapnpSerializer.Serialize` encodes the entry using `microservice-toolbox/go/pkg/schemas/logger`
- **Then** it borrows `capnp.SingleSegment(nil)`, recycles the arena via `defer msg.Release()`, maps all 12 level ordinals verbatim, elides empty optional text pointers (zero-alloc null decoding in Rust `log-server`), and emits packed bytes (`4 allocs/op`, `816 B/op`)

### Scenario 2: Single-Allocation 8-Column Text Parity (`TextSerializer`)
- **Given** a `LogEntry` with ASCII or multi-byte UTF-8 metadata, CR/LF newlines, and optional stack traces
- **When** `TextSerializer.Serialize` formats the line
- **Then** it allocates a single pre-sized byte buffer (`1 alloc/op`, `536 ns/op`, `352 B/op`), escapes `\r\n`/`\n` -> ` | ` and `\r` -> space, preserves exact `watchdog-agent/src/shipper/parser.go` fixed-width column offsets (`ts[0:33]`, `host[34:46]`, `logger[47:69]`, `level[70:80]`, `file[81:101]`, `func[102:127]`, `line[128:134]`, `msg[135:]`), and aligns multi-byte UTF-8 runes identically to Rust `log-server`

### Scenario 3: Large Payload (>64KB) & Container JSONL (`JSONSerializer`)
- **Given** a `128 KB` log payload or a `CloudNative` container entry
- **When** encoded via `CapnpSerializer` or `JSONSerializer`
- **Then** `CapnpSerializer` grows the pooled segment transparently and round-trips all 128KB without truncation (`TestCapnpSerializer_LargePayloadOver64KBAndEmptyFields`)
- **And** `JSONSerializer` emits valid single-line Unix-LF (`\n`) JSON (`1 alloc/op`)

## 🛠️ Technical Constraints
- **SSoT Schema**: Consumes `github.com/Bastien-Antigravity/microservice-toolbox/go/pkg/schemas/logger` exclusively (zero local `.capnp` copies).
- **Framing**: SafeSocket handles 4-byte Big-Endian framing and 0-length heartbeats underneath `WriterSink`.

---
*Back-link: [[06-Microservices/Flexible-Logger-Hub]]*
