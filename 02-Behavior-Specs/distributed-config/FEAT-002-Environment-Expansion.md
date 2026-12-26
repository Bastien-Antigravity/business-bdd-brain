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
# Feature: Environment Variable Expansion

## 🎯 Business Intent
- **User Story**: As a cloud architect, I want to inject environment-specific settings and defaults into YAML configuration files using `${VAR}`, `${VAR:default}`, and `${VAR:-default}` syntax without modifying static templates or mutating quoted boolean strings.
- **Problem Solved**: Enables portable single-template YAML deployments across local, Docker, and production topologies with deterministic, single-pass expansion.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Standard Variable Expansion (`${VAR}`)
- **Given** an environment variable `DB_HOST=prod-db.internal`
- **And** a YAML configuration containing `host: "${DB_HOST}"`
- **When** `ProcessNode` traverses the parsed `yaml.Node` AST
- **Then** `host` expands in a single pass to `"prod-db.internal"`

### Scenario 2: Variable with Default Value (`${VAR:default}` & `${VAR:-default}`)
- **Given** `LOG_LEVEL` is unset (or empty for `${VAR:-default}`)
- **And** a YAML configuration containing `level: "${LOG_LEVEL:INFO}"` or `level: "${LOG_LEVEL:-INFO}"`
- **When** `ProcessNode` expands the node
- **Then** the scalar resolves to `"INFO"`

### Scenario 3: Missing Variable without Default Expands to Empty String
- **Given** `OPTIONAL_ENDPOINT` is NOT set
- **And** a YAML configuration containing `endpoint: "${OPTIONAL_ENDPOINT}"`
- **When** `ProcessNode` expands the node
- **Then** the placeholder resolves deterministically to `""` (empty string) in a single pass without recursive re-expansion or noisy per-key warnings

### Scenario 4: Quoted Boolean String Preservation
- **Given** a YAML scalar explicitly quoted as `"true"` or `'false'` (including after `${VAR:true}` expansion on a quoted node)
- **When** `ProcessNode` normalizes the node tag
- **Then** explicitly quoted scalars keep `!!str` type so Go/YAML string maps never fail unmarshaling, while unquoted `true`/`false` retain `!!bool`

## 🛠️ Technical Constraints
- **Implementation**: Single-pass regex AST expansion in `src/loader/loader.go` (`ProcessNode`), operating strictly on `yaml.ScalarNode` values after YAML parse and before struct decode.
- **Zero Recursive Expansion**: Environment values containing `${...}` literals are treated as literal data and NOT recursively re-expanded, preventing variable-injection cycles.
- **Secrets Compatibility**: `ENC(...)` tokens are preserved untouched during expansion and decrypted strictly on-demand (`FEAT-006`).
