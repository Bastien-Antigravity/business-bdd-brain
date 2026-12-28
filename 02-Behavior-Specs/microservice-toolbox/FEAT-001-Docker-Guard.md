---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-001
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Docker Guard (Network Isolation)

## 🎯 Business Intent
- **User Story**: As a DevOps engineer, I want my microservices to automatically protect container YAML DNS routing so that CLI host/port overrides never break service discovery inside Docker clusters.
- **Problem Solved**: Prevents hardcoded CLI network overrides from overwriting orchestrated DNS/IP configuration while keeping `connectivity.Resolver` strictly config-verbatim.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Config-Verbatim Preservation in Container (`connectivity.Resolver`)
- **Given** a microservice running inside a Docker container (`DOCKER_ENV=true`)
- **And** the validated `AppConfig` specifies a configured IP/host and port (e.g., `127.0.0.1:8080` or `config-server:3306`)
- **When** the toolbox resolves the bind or capability address via `connectivity.Resolver`
- **Then** it must preserve the configured `AppConfig` IP/host and port verbatim without rewriting to `0.0.0.0` or substituting fallback addresses
- **And** it must fail fast if the configured IP or port is empty

### Scenario 2: Suppression of CLI Network Overrides
- **Given** a containerized microservice (`DOCKER_ENV=true`)
- **When** a user attempts to override the host or port via CLI flags (`--host 192.168.1.50`, `--port`, `--grpc_host`, `--grpc_port`)
- **Then** the Docker Guard detects `DOCKER_ENV=true`
- **And** it strictly ignores the CLI network overrides to preserve orchestrated YAML routing
- **And** it emits a structured `WARNING` through the injected `Logger` (never bare `print()`/`println!()`)

### Scenario 3: Local Development (No Docker)
- **Given** a microservice running directly on a host OS (`DOCKER_ENV` unset or not `"true"`)
- **When** the user provides `--name my-svc --host 127.0.0.1 --port 9000` via CLI
- **Then** the toolbox applies the override to `capabilities.my-svc`
- **And** `connectivity.Resolver` preserves the resulting `AppConfig` host/port verbatim

## 🛠️ Technical Constraints
- **Detection**: MUST check `DOCKER_ENV == "true"` exclusively (literal `/.dockerenv` and `CONTAINER` env overrides are prohibited by `DOCKERENV_PROHIBITED` and `TOOLBOX_ENV_OR_FALLBACK_LEAK`).
- **Flags**: Impacted flags: `--host`, `--port`, `--grpc_host`, `--grpc_port`.

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
