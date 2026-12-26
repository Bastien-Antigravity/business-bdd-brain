---
microservice: distributed-config
type: note
status: active
tags:
- '#service/distributed-config'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# Feature: Multi-Profile Strategies

## 🎯 Business Intent
- **User Story**: As a developer, I want the library to behave differently depending on the environment (Prod, Dev, Standalone) so that I don't accidentally connect to production databases from my laptop.
- **Problem Solved**: Enforces environmental boundaries and defines specific sync behaviors for each profile.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Production Strategy (Full Sync)
- **Given** the "production" profile is active
- **When** the library initializes
- **Then** it must validate local/env profile IPs (`CheckProductionIPs`) and unique `(IP, Port)` endpoints (`ValidateUniquePorts`) before opening a socket
- **And** it must attempt to connect to the remote Config Server (`GET_SYNC`) and start background `Watch()` self-healing
- **And** if the Config Server is temporarily unreachable at startup while a valid local/env seed satisfies mandatory services (`log_server`, `config_server`) and unique ports, it must log a `WARNING` and boot with a disconnected client scheduled for background `Watch()` recovery (failing fast if mandatory services, profile IPs, or unique ports fail validation)

### Scenario 2: Staging Strategy (Read-Only Environment-First Sync)
- **Given** the "staging" profile is active (`ReadOnly: true`, `RequireFile: false` — Environment-First parity with `production`)
- **When** the library initializes
- **Then** local YAML is optional (failing fast only if an explicit `CONFIG_PATH` is missing or if mandatory services/unique ports fail post-hydration), connects to the remote Config Server for read-only synchronization (`GET_SYNC` + `Watch()`), and disables outbound `Sync()`
- **And** `SetWithOutcome`, `SetWithOCC`, and `DeleteKeysWithOutcome` must return `WriteRejected` without propagating mutations to the server (legacy `Set()` mutates locally only)

### Scenario 3: Standalone Strategy (Offline)
- **Given** the "standalone" profile is active
- **When** the library initializes
- **Then** it must NOT attempt to connect to any remote server
- **And** it should rely exclusively on local YAML files and Environment Variables
- **And** the Service Registry should be empty or populated from local mocks

### Scenario 4: Test Strategy (`NewTestStrategy()` on `CloudStrategy`)
- **Given** the "test" profile is active
- **When** the library initializes
- **Then** `factory.NewStrategy("test")` returns `strategies.NewTestStrategy()` (`CloudStrategy` with `Profile: "test"`, `ReadOnly: false`, `RequireFile: true`, defined in `src/strategies/cloud.go`) with zero hardcoded `127.0.0.1` or `127.0.0.2` defaults
- **And** it enforces `CheckTestIPs` when `CHECK_TEST_IPS=true`, enforces `ValidateUniquePorts()`, and syncs with `config-server` when reachable

## 🛠️ Technical Constraints
- **Profiles**: Supported values: `production`, `staging`, `test`, `standalone`.
- **Inheritance**: Profiles should inherit from a `common` base configuration if present in the YAML.
