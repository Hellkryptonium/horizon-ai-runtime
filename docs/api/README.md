# API

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

Functional HTTP route inventory and worker message contract. This is not a security review or an OpenAPI specification. Source definitions are authoritative.

## HTTP Routes

| Prefix | Methods and paths | Contract summary | Source |
|---|---|---|---|
| `/health` | GET | Static service status | [health](../../apps/control-plane/src/modules/health/health.routes.ts#L5) |
| `/api/config` | GET | Returns API base URL/config | [app](../../apps/control-plane/src/app.ts#L50) |
| `/api/auth` | POST `/register`, POST `/login`, GET `/me`, POST `/logout`, PATCH/DELETE `/me` | Account/session operations; request schemas in auth service | [routes](../../apps/control-plane/src/modules/auth/auth.routes.ts#L8) |
| `/api/keys` | GET/POST `/`, DELETE `/:keyId` | API-key metadata lifecycle | [routes](../../apps/control-plane/src/modules/api-keys/api-keys.routes.ts#L8) |
| `/api/workers` | POST `/enrollment`, POST `/enroll`, POST `/:workerId/heartbeat`, GET `/`, DELETE `/:workerId` | Enrollment, registry, resource heartbeat, revoke | [routes](../../apps/control-plane/src/modules/workers/worker.routes.ts#L29) |
| `/api/workers` | GET `/:workerId/deployments/pending`, POST `/:workerId/deployments/:deploymentId/ack` | Worker deployment polling/ack contract | [routes](../../apps/control-plane/src/modules/workers/worker.routes.ts#L37) |
| `/api/workers` | GET `/:workerId/runtime/health`, GET `/:workerId/models/status`, GET `/:workerId/terminal/history`; POST `/:workerId/runtime/install`, POST `/:workerId/models/pull`, POST `/:workerId/terminal` | Worker provisioning and constrained terminal operations | [routes](../../apps/control-plane/src/modules/workers/worker.routes.ts#L43) |
| `/api/scheduler` | POST `/select` | Resource requirement request; compatible worker projection | [routes](../../apps/control-plane/src/modules/scheduler/scheduler.routes.ts#L7) |
| `/api/models` | POST/GET `/`, GET/PATCH/DELETE `/:modelId` | Model catalog CRUD | [routes](../../apps/control-plane/src/modules/models/models.routes.ts#L7) |
| `/api/deployments` | POST/GET `/`, GET/PATCH/DELETE `/:deploymentId`, POST `/:id/stop`, `/restart`, `/inference` | User deployment lifecycle and prompt inference | [routes](../../apps/control-plane/src/modules/deployments/deployments.routes.ts#L17) |
| `/api/inference` | GET `/requests`, `/usage`, `/deployments/:id/replicas` | Request, usage, replica reads | [routes](../../apps/control-plane/src/modules/inference/inference.routes.ts#L9) |
| `/api/marketplace` | GET workers/connections/deployment-requests; POST connection and deployment requests/decisions | Marketplace workflow | [routes](../../apps/control-plane/src/modules/marketplace/marketplace.routes.ts#L18) |
| `/v1` | POST `/deployments/:deploymentId/inference`, POST `/chat/completions` | API-key inference; chat format is OpenAI-like but limited | [routes](../../apps/control-plane/src/modules/deployments/deployments.routes.ts#L42) |

## Request Constraints

- Account: registration name 1–255, email format, password 8–128; login email and nonempty password ([schemas](../../apps/control-plane/src/modules/auth/auth.service.ts#L8)).
- Worker registration: positive CPU/total RAM, nonnegative available RAM, architecture/OS, and available RAM ≤ total; heartbeat requires nonnegative RAM ([schemas](../../apps/control-plane/src/modules/workers/worker.service.ts#L6)).
- Model: required name/version/format/runtime, positive size/RAM, architecture; nonnegative optional VRAM; GPU-required models require VRAM; Docker image ID has additional pattern validation ([schema](../../apps/control-plane/src/modules/models/models.validation.ts#L3)).
- Deployment create: model/worker UUIDs, up to 16 optional additional worker IDs, optional name ([schema](../../apps/control-plane/src/modules/deployments/deployments.validation.ts#L3)).
- Scheduler: at least one resource requirement ([schema](../../apps/control-plane/src/modules/scheduler/scheduler.types.ts#L5)).
- Chat completion: model, nonempty system/user/assistant messages, and deployment identifier; response includes choices and estimated token usage ([controller](../../apps/control-plane/src/modules/deployments/deployments.controller.ts#L22)).

## Authentication and Errors

The application has session-based account APIs, API-key inference APIs, and worker enrollment/connection protocols. Exact middleware composition is in route sources; this functional catalog does not enumerate security findings. Common validation errors return 400, missing records 404, state/resource conflicts 409, and unexpected errors use the central error handler ([handler](../../apps/control-plane/src/middleware/error-handler.ts#L1)).

## Worker WebSocket

Message version 1 carries type, request ID, worker ID, and payload. Families cover hello/ping, deployment, inference, stop, provisioning, and terminal results ([protocol](../../apps/control-plane/src/modules/workers/worker.protocol.ts#L1)). See [worker protocol](../worker/protocol.md).

## Limitations and Verification

No generated OpenAPI/AsyncAPI specification exists. Response DTOs are not centrally generated; current routes and Zod schemas are source-of-truth. Endpoint inventory cross-checked against `app.ts` and module route factories.