---
microservice: universal-logger
feature_id: FEAT-001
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
# Feature: Unified Bootstrap Orchestration

## 🎯 Business Intent
- **User Story**: As a developer, I want to initialize both logging and configuration with a single call so that I don't have to manually wire them together or manage two separate lifecycles.
- **Problem Solved**: Eliminates the "Bootstrap Spaghetti" where services start logging before they have a configuration, or use inconsistent settings for the two.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Full System Boot (Standard)
- **Given** a profile name "production"
- **When** the `UniversalBootstrap` is called
- **Then** it should first initialize the `distributed-config` engine
- **And** it should use that configuration to discover the `log_server` address
- **And** it should then initialize the `flexible-logger` using that address
- **And** finally, it should return a single Session Handle that manages both

### Scenario 2: Logging with Injected Configuration
- **Given** an existing `distributed-config.Config` object (already loaded)
- **When** a new Logger is initialized via the Universal Bootstrap
- **Then** it should REUSE the provided configuration object instead of loading a new one
- **And** any live updates to the configuration must immediately impact the logger's behavior (e.g. log level changes)

### Scenario 3: Bootstrap Failure (Atomic)
- **Given** an invalid profile name
- **When** the bootstrap is attempted
- **Then** the initialization must fail atomicaly
- **And** if the config engine started, it must be closed before returning the error
- **And** no Session Handle should be created

## 🛠️ Technical Constraints
- **Dependency Injection & `AppConfig` Propagation**: `InitE` and `InitWithOptionsE` MUST support passing `BootstrapOptions.AppConfig` (propagating `local.<svc>.tls`, `local.<svc>.log_dir`, rotation, and drain settings into `flexible-logger`) or `BootstrapOptions.ExistingConfig`.
- **Fail-Fast Validation**: Non-empty service name and strict canonical log levels (`ParseLevelStrict`) MUST be validated on the cold path; startup failures close any owned config before returning the error.
