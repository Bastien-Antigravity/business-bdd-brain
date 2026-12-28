---
microservice: microservice-toolbox
type: behavior-spec
feature_id: FEAT-007
status: active
tags:
- '#service/microservice-toolbox'
- '#type/behavior-spec'
- '#state/active'
- '#zone/2-bdd'
---
# Feature: Declarative `ServiceSpec`, `ExchangeContracts` & Platform Schema SSoT

## 🎯 Business Intent
- **User Story**: As a fleet architect, I want every microservice to publish its live OpenMFE specification and machine-extracted protocol contracts (`gRPC`, `Cap'n Proto`, `HTTP/REST`, `NATS`) through one standardized toolbox engine backed by a single Platform Schema SSoT (`logger.capnp`, `notifier.capnp`).
- **Problem Solved**: Prevents UI contract fabrication, eliminates hand-rolled `/api/v1/register` retry loops, and eradicates duplicate `logger.capnp` / `notifier.capnp` schemas across repositories.

## 🎬 Scenarios (Gherkin)

### Scenario 1: Fail-Fast Validation & Automatic `AppConfig` Enrichment
- **Given** a microservice invoking `spec.BuildSpecFromConfig` or `spec.PublishWithLifecycle`
- **When** mandatory identity fields (`Name`, `Tag`, `Layer`, `Category`, `Description`, `DocLink`, `Protocol`, `Framing`) are provided alongside a valid `AppConfig`
- **Then** the toolbox auto-populates `URL` (resolved for Docker/native MFE), `%s` port placeholders in `Framing`, `Version` (strictly via `appConfig.GetVersion()`), `DataStructure` (`ports`, `node`, `capability`), `NavRoute`, `Canvas`, and `Health`
- **When** any mandatory field or `web_interface` capability is missing
- **Then** `PublishWithLifecycle` fails fast synchronously before spawning the background registration worker

### Scenario 2: Comment-Safe IDL & Route Contract Extraction
- **Given** `.proto` source or `protoreflect` descriptors, `.capnp` wire schemas (`LoggerCapnpSchema` / `NotifierCapnpSchema`), or a live FastAPI app
- **When** services call `ExtractProtoTextOperations`, `ExtractProtoDescriptorOperations`, `ExtractCapnpOperations`, or `extract_fastapi_operations`
- **Then** commented-out RPCs/structs are ignored and live operations are wrapped into a typed `ContractsEnvelope` (`reliable`, `exhaustive`, UTC `generatedAt`)
- **And** pure C11 consumers serialize identical JSON envelopes via `cpp/include/microservice_toolbox/spec/contracts.h`

### Scenario 3: Logger-Agnostic Spec Publishing & Platform Schema SSoT
- **Given** a Go service injecting any pure 11-level `logger.Logger` (e.g., `flexible-logger` without `universal-logger`)
- **When** it calls `spec.PublishWithLifecycle` or `spec.PublishSync`
- **Then** `go/pkg/spec` accepts `toolbox_logger.Logger` directly with zero `universal-logger` dependency
- **And** `logger.capnp` / `notifier.capnp` reside exclusively in `microservice-toolbox` (`DUPLICATE_PLATFORM_SCHEMA` / `LEGACY_LOCAL_SCHEMA_IMPORT` enforced mechanically)

## 🛠️ Technical Constraints
- **Background Lifecycle**: `PublishWithLifecycle` registers context cancellation in `lifecycle.Manager` and retries with bounded exponential backoff + jitter (`MaxRetries: -1`).
- **M2M Auth**: Attaches `Authorization: Bearer <token>` when `local.<cap>.m2m_token` / `local.m2m_token` / `BASTIEN_M2M_TOKEN` is configured.

---
*Back-link: [[06-Microservices/Microservice-Toolbox-Hub]]*
