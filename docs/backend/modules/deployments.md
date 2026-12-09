# Deployments Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source Structure

Coordinates model lookup, worker compatibility checks, direct command delivery, status updates, inference, stop/restart, and worker-facing deployment handlers.

| File under `apps/control-plane/src/modules/deployments/` | Responsibility |
|---|---|
| `deployments.routes.ts` | User and public inference router factories |
| `deployments.controller.ts` | HTTP validation and domain-error mapping |
| `deployments.service.ts` | Deployment lifecycle and inference orchestration |
| `deployments.repository.ts` | Deployment persistence/status operations |
| `replica.repository.ts` | Replica persistence and concurrency claims |
| `deployments.validation.ts` | Create/update Zod schemas |
| `deployments.types.ts` | DB-derived deployment types |
| `deployments.routes.test.ts`, `deployments.service.test.ts` | Route/service tests |

## API and Functions

Session-facing routes: create/list/get/rename/delete, stop, restart, and inference under `/api/deployments` ([routes](../../../apps/control-plane/src/modules/deployments/deployments.routes.ts#L17)). API-key routes under `/v1` support per-deployment inference and chat completions ([same router](../../../apps/control-plane/src/modules/deployments/deployments.routes.ts#L42)). Create accepts `modelId`, explicit `workerId`, optional `workerIds` (max 16), and optional name ([validation](../../../apps/control-plane/src/modules/deployments/deployments.validation.ts#L3)). Rename accepts a nonempty name. Inference accepts a nonempty prompt; chat completions accept model/messages and deployment ID ([controller](../../../apps/control-plane/src/modules/deployments/deployments.controller.ts#L22)).

| Function | Inputs → result | Side effects/edge behavior |
|---|---|---|
| `createDeployment(input, userId, workerOwnerId?)` | Model/worker selection → `Deployment` | Reads model/worker, validates compatibility, persists deployment, sends WebSocket command; send failure marks failed |
| `inferDeployment(deploymentId, userId, prompt, requestId?)` | Deployment/request → string | Checks deployment/runtime availability; enqueues; runs at most two attempts via inference queue |
| `stopDeployment(id, userId)` | Deployment ID/owner → deployment | Transitions through STOPPING, requests worker stop, then STOPPED or FAILED |
| `restartDeployment(id, userId)` | Deployment ID/owner → deployment | Validates worker/model and sends a new deployment command |
| `getPendingDeploymentsForWorker(workerId)` | Worker ID → deployment/model pairs | Reads only scheduled rows |
| `acknowledgeDeployment(workerId, deploymentId, accepted)` | Worker/deployment IDs and decision → void | Validates worker assignment and scheduled status |

Sources: [service](../../../apps/control-plane/src/modules/deployments/deployments.service.ts#L19), [repository](../../../apps/control-plane/src/modules/deployments/deployments.repository.ts#L6), [controller](../../../apps/control-plane/src/modules/deployments/deployments.controller.ts#L25).

## Algorithms, Dependencies, Errors

The service performs constant-count reads/writes per primary create path plus optional per-replica operations; replica selection scans rows ordered by active count. Uses shared Express, Zod, Drizzle, worker repository/connection manager, model service, and inference queue ([backend index](../README.md)). No external runtime is called directly; commands go over WebSocket.

Domain outcomes include model/worker not found, offline/incompatible worker, not-running deployment, inference failure, active-delete conflict, stop failure, and queue-full. Controllers map common cases to 4xx/5xx responses; unexpected errors pass onward.

## Limitations, Tests, Related

Deployment creation currently accepts an explicit worker and does not invoke `SchedulerService`. The `SCHEDULED` polling/ack path is separate from direct command dispatch; acknowledgment currently validates but does not mutate state. Automatic failover is absent. Tests: [service](../../../apps/control-plane/src/modules/deployments/deployments.service.test.ts), [routes](../../../apps/control-plane/src/modules/deployments/deployments.routes.test.ts). Related: [scheduler](scheduler.md), [inference](inference.md), [state machine](../../architecture/state-machines.md), [API](../../api/README.md).