---
microservice: universal-logger
feature_id: FEAT-012
type: behavior-spec
status: active
tags:
- '#service/universal-logger'
- '#domain/observability'
- '#layer/library'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: VBA Message Loop Hook

## 🎯 Business Intent
- **User Story**: As a VBA developer, I want the configuration updates to be processed even if Excel is busy (e.g., during a long calculation), so that my system state is always current.
- **Problem Solved**: Ensures the "Heartbeat" of the Windows message pump continues even when the main thread is occupied by VBA code.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Processing the Message Queue
- **Given** an active `HWND_MESSAGE` window created by the bridge
- **When** the Go core posts a message
- **Then** the VBA application must periodically call `DoEvents` or use a `PeekMessage` loop
- **And** it must correctly dispatch the message to the internal `UniLog_WndProc` handler

### Scenario 2: Synchronous Wait (Deadlock Prevention)
- **Given** a VBA thread that is waiting for a configuration value
- **When** a message is posted from Go
- **Then** the VBA side must NOT block indefinitely (Deadlock)
- **And** it must allow the Windows Message queue to process the pending update before continuing

### Scenario 3: Proxy Window Lifetime & Safe Drain
- **Given** an active hidden `HWND_MESSAGE` proxy window
- **When** `StopConfigWatcher()` is invoked on VBA teardown
- **Then** it MUST unregister the `HWND` from Go FIRST (`UniLog_RegisterVBAWindow(handle, 0, 0)`), drain already-queued `UNILOG_UPDATE_MSG` payloads via `PeekMessageA` freeing each `lParam` with `UniLog_FreeString`, restore the original `WndProc`, and finally call `DestroyWindow`

## 🛠️ Technical Constraints
- **Subclassing**: Optional but recommended for high-performance message interception.
- **Threading**: This logic ensures that the cross-thread communication remains "Non-Blocking" for both Go and Excel.
