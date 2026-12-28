---
microservice: flexible-logger
type: behavior-spec
feature_id: FEAT-005
status: active
tags:
- '#service/flexible-logger'
- '#domain/observability'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Independent Notification Channel (`LocalNotifier` & Lock-Free `RemoteNotifier`)

## 🎯 Business Intent
- **User Story**: As an SRE, I want `WARNING`, `ERROR`, and `CRITICAL` events to flow through a dedicated notification channel decoupled from standard log sinks so that operators and in-process handlers react immediately even when primary log pipelines are congested.
- **Problem Solved**: Prevents alert lag caused by log sink congestion while preventing panic races on channel teardown and alert storms under burst traffic.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Severity-Gated Independent Dispatch (`level >= WARNING`)
- **Given** a `LogEngine` with an attached `interfaces.Notifier`
- **When** a log event with level `WARNING` (`9`), `ERROR` (`10`), or `CRITICAL` (`11`) is emitted
- **Then** `LogEngine.dispatchEntry` constructs a `NotifMessage` and dispatches it via `Notifier.Notify` independently of the main `Sink` pipeline
- **And** events below `WARNING` (`DEBUG`..`REPORT`) do not trigger notifications

### Scenario 2: Lock-Free `RemoteNotifier` over `auto-hello` mTLS & `LiveConfig`
- **Given** a `RemoteNotifier` configured via `AppConfig` (`capabilities.notif_server`, `local.<svc>.tls`, `common.tls_mode`)
- **When** high-severity alerts or throttled `AsyncSink` drop alerts are emitted
- **Then** `RemoteNotifier.Notify` enqueues lock-free (`sendState` atomic CAS gate, zero mutexes), its background worker serializes canonical SSoT `NotifierMsg` Cap'n Proto payloads (recycling arenas via `msg.Release()`), and transmits over `auto-hello:<service>` with `liveCapWriter` endpoint refresh on reconnect
- **And** `RemoteNotifier.Close()` drains active senders atomically and enforces a bounded `drainTimeout` (`nil`, `ErrNotifierDrainTimeout`, or `ErrNotifierWorkerStalled`)

### Scenario 3: Panic-Free In-Process `LocalNotifier`
- **Given** an application subscribing via `LocalNotifier.SetQueue(ch)` (`NewNotifLogger` or `UseLocalNotif: true`)
- **When** alerts arrive concurrently with `SetQueue(nil)` or `Close()`
- **Then** `LocalNotifier` synchronizes non-blocking sends under `sync.RWMutex`, tracks overflows in `DroppedCount()`, and guarantees zero `send on closed channel` panics once `SetQueue(nil)` or `Close()` returns

## 🛠️ Technical Constraints
- **Separation**: Notifiers MUST NOT share `AsyncSink` buffers.
- **Throttling**: Saturated `RemoteNotifier` queues emit CAS-throttled canonical `WARNING` notices (`60s` default window) and expose `DroppedCount()`.

---
*Back-link: [[06-Microservices/Flexible-Logger-Hub]]*
