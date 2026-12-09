# Inference Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source Structure

Owns process-local request queueing, durable request/usage operations, and authenticated history reads.

| File under `apps/control-plane/src/modules/inference/` | Responsibility |
|---|---|
| `inference.queue.ts` | Per-deployment queue, one active task/deployment, retry, usage estimate |
| `inference.repository.ts` | Request and usage persistence/listing |
| `inference.routes.ts` | Request history, usage, and replica reads |

## Functions and Data Flow

`InferenceQueue.enqueue({ requestId?, deploymentId, userId, prompt, run })` returns a promise of response text. It rejects when the waiting queue has 100 entries, persists QUEUED, and pumps the task. The pump marks RUNNING, retries at most twice, then stores success/failure and usage; estimated tokens use `ceil(length / 4)` with a minimum of one ([queue](../../../apps/control-plane/src/modules/inference/inference.queue.ts#L5), [enqueue](../../../apps/control-plane/src/modules/inference/inference.queue.ts#L30), [pump](../../../apps/control-plane/src/modules/inference/inference.queue.ts#L46)). Per-deployment execution is serialized. Array shift is O(n) in queue length; queue size is bounded. There is no global queue cap.

Repository operations include `listForUser(userId, deploymentId?)` (latest 100), `listUsageForUser(userId)` (latest 100), `create`, `markRunning`, `succeed`, `fail`, and `recordUsage` ([repository](../../../apps/control-plane/src/modules/inference/inference.repository.ts#L9)).

## API and Dependencies

`GET /api/inference/requests?deploymentId=...`, `/usage`, and `/deployments/:deploymentId/replicas` require the application session middleware ([routes](../../../apps/control-plane/src/modules/inference/inference.routes.ts#L9)). Repository queries use Drizzle; replica listing delegates to the deployments replica repository. The public inference routes are composed by the deployments module.

Dependencies: shared Express, Drizzle, Node crypto, and deployment repositories; no external queue service. Errors include queue-full and worker/runtime failures propagated through deployment controllers.

## Limitations, Tests, Related

Queue state is process-local; persisted QUEUED/RUNNING rows are not replayed after restart. Request records can include inference inputs/output; this public reference does not define retention policy. No dedicated queue/repository test exists. Related: [deployments](deployments.md), [data flow](../../architecture/data-flow.md), [API](../../api/README.md), [testing](../../testing/README.md).