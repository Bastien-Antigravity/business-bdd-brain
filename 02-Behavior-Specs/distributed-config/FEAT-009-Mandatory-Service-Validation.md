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
# Feature: Mandatory Service Validation

## 🎯 Business Intent
- **User Story**: As a system architect, I want to ensure that every microservice has at least a Log Server and a Config Server configured so that I don't have "blind" services running in production.
- **Problem Solved**: Enforces a minimum "Ecosystem Standard" during the boot phase.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Valid Ecosystem Configuration
- **Given** a YAML config containing both `log_server` and `config_server` capabilities
- **And** all mandatory fields (ip, port, name) are present
- **When** `ValidateMandatoryServices()` is called
- **Then** the validation should pass
- **And** the service should continue its startup

### Scenario 2: Missing Mandatory Service
- **Given** a YAML config that is missing the `log_server` capability
- **When** `ValidateMandatoryServices()` is called
- **Then** it should return a "Mandatory Service missing" error
- **And** the service should abort startup

### Scenario 3: Missing Required Fields within a Service
- **Given** a `config_server` capability is present
- **But** it is missing the `ip` field
- **When** validation occurs
- **Then** it should detect the missing field within the schema
- **And** return a validation error

### Scenario 4: Duplicate Endpoint `(IP, Port)` Rejection
- **Given** a configuration where two capabilities (or TCP/gRPC/REST endpoints) bind to the same `(IP, Port)` (accounting for `localhost == 127.0.0.1`, bracketed IPv6, and `0.0.0.0`/`::` wildcards)
- **When** `ValidateUniquePorts()` runs during strategy load or `ApplyFileOverride`
- **Then** it must return a `"duplicate endpoint detected"` error fail-fast before contacting `config-server` or starting `Watch()`

## 🛠️ Technical Constraints
- **Scope**: Validation MUST cover mandatory services (`log_server` and `config_server` via `ValidateMandatoryServices()`) AND unique `(IP, Port)` enforcement across TCP, gRPC, and REST (`ValidateUniquePorts()`).
- **Timing**: Profile IP and unique-port validation MUST occur after YAML loading and environment expansion BEFORE any network activity (`CloudStrategy.Load`), and again post-hydration alongside `ValidateMandatoryServices()` before starting `Watch()` or `Sync()`.
