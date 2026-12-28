---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-003
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: CLI Flag Precedence & Fail-Fast Override Targeting

## 🎯 Business Intent
- **User Story**: As an operator, I want explicit, fail-fast CLI flags (`--name`, `--host`, `--port`, `--grpc_host`, `--grpc_port`, `--conf`, `--log_level`, `--key`, `--profile`, `--config_mode`) so that runtime overrides target the exact service cleanly without silently mutating unrelated capabilities.
- **Problem Solved**: Prevents accidental cross-service config corruption (such as silently defaulting unnamed overrides to `config_server`) and ensures invalid flags fail immediately at boot.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Scoped CLI Overriding YAML
- **Given** a YAML configuration defining `common.name: my-svc` and `capabilities.my-svc.port: "8080"`
- **When** the microservice starts on a native host with `--port 9090`
- **Then** `capabilities.my-svc.port` resolves to `"9090"`
- **And** sibling capabilities in the YAML remain untouched

### Scenario 2: Fail-Fast on Unnamed Network Override
- **Given** a configuration with no `common.name` and no `--name` flag
- **When** the user passes `--host 10.0.0.1` or `--port 9090`
- **Then** `applyCLIOverrides` fails fast with an explicit error requiring `--name` or `common.name`
- **And** it MUST NOT silently fall back to overriding `capabilities.config_server`

### Scenario 3: Standard Flag Set & Unknown-Flag Rejection
- **Given** any microservice using Go (`ParseCLIArgsE`), Python (`parse_cli_args`), Rust (`ToolboxArgs`), or C++ (`CommandLine::Parse`)
- **When** standard flags (`--name`, `--host`, `--port`, `--grpc_host`, `--grpc_port`, `--conf`, `--log_level`, `--key`, `--profile`/`-p`, `--config_mode`) are passed
- **Then** all four languages apply identical precedence over YAML and remote sync values
- **And** unknown/malformed flags fail fast on the cold startup path

## 🛠️ Technical Constraints
- **Go Parser**: `ParseCLIArgsE` uses `pflag.NewFlagSet(..., pflag.ContinueOnError)` with read-only typed shadow mirroring for pre-parsed stdlib `flag.CommandLine`.
- **Docker Guard**: Network flags are suppressed with a `WARNING` log when `DOCKER_ENV=true` ([[FEAT-001-Docker-Guard]]).

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
