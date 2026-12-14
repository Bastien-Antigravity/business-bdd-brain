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
# Feature: Configuration Precedence

## 🎯 Business Intent
- **User Story**: As a developer, I want to understand which configuration source takes priority when the same key exists in multiple places (YAML, Server, Defaults) so that I can predict the final system state.
- **Problem Solved**: Provides a deterministic "Truth Hierarchy" for configuration resolution.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Explicit Profile YAML Overrides Server Capabilities
- **Given** a baseline transport default in `src/core/defaults.go` (e.g., `RequestTimeoutMS="5000"`)
- **And** a capability value hydrated from the remote Config Server
- **And** an explicit profile YAML file (`<profile>.yaml` or `CONFIG_PATH`) overriding that capability field
- **When** the configuration is loaded
- **Then** the explicit profile YAML value must override the server capability baseline
- **But** if `ResolveConfigPath` fell back to `standalone.yaml` as an implicit seed while connected to `config-server`, server-hydrated capabilities take precedence over the seed

### Scenario 2: Remote Server Hydrates Unspecified Capabilities
- **Given** no explicit local capability override for a key
- **And** a value in the remote Config Server `max_connections=500`
- **When** the service starts and syncs
- **Then** the final value must be "500"

### Scenario 3: Environment Variable Priority
- **Given** a YAML config using expansion: `api_key: "${ENV_API_KEY:fallback}"` (or `${ENV_API_KEY:-fallback}`)
- **And** the environment variable `ENV_API_KEY` is set
- **When** the loader processes the file
- **Then** the expanded environment value must be used as the YAML value
- **And** it must therefore override any server-side or code-default values

## 🛠️ Technical Constraints
- **Hierarchy Order (High to Low)**:
    1. Explicit Profile YAML / `CONFIG_PATH` (with expanded `${VAR:default}` / `${VAR:-default}` Environment Variables)
    2. Remote Config Server (`LiveConfig` atomic sync; wins over implicit `standalone.yaml` seed fallback)
    3. Minimal `CommonConfig` transport/observability baselines in `src/core/defaults.go` (zero hardcoded service IPs or ports)
