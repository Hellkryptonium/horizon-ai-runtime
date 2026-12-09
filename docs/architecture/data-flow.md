# Data Flow

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

Describe network calls, persistence ownership, and process-local state without duplicating endpoint details in [API](../api/README.md).

## Protocols

| Path | Protocol | Purpose | Source |
|---|---|---|---|
| Browser → web | HTTP | Page delivery | [Next config](../../apps/web/next.config.mjs#L1) |
| Browser → control plane | JSON HTTP; cookie credentials in client | Dashboard and account operations | [client](../../apps/web/lib/api/client.ts#L8) |
| Worker → control plane | JSON HTTP | Enrollment and heartbeat | [registration](../../workers/agent/src/registration/register.ts#L17), [heartbeat](../../workers/agent/src/heartbeat/heartbeat.ts#L25) |
| Worker ↔ control plane | Versioned JSON WebSocket messages | Commands, correlated results, ping/pong | [protocol](../../apps/control-plane/src/modules/workers/worker.protocol.ts#L1), [manager](../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L101) |
| Control plane → PostgreSQL | Neon serverless HTTP through Drizzle | Durable metadata and inference records | [DB client](../../apps/control-plane/src/db/client.ts#L1) |
| Worker → runtime | Local HTTP | Ollama generation or FastAPI health/predict | [Ollama](../../workers/agent/src/runtime/ollama.runtime.ts#L28), [FastAPI adapter](../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L82) |

## Persistence

PostgreSQL tables cover account/access records, worker enrollment and resource records, models, deployments, replicas, marketplace requests, inference requests/usage, and API-key metadata ([schema](../../apps/control-plane/src/db/schema.ts), [migrations](../../apps/control-plane/drizzle/meta/_journal.json#L1)). Sensitive access-control column semantics are not enumerated here. Table relationships and migrations are indexed in [database docs](../database/README.md).

No jobs, raw resource-usage, or credit-ledger table exists. Model weights are not in PostgreSQL; the active worker expects local runtime/model availability.

Inference requests pass through a per-deployment in-memory queue, then persistent request/usage operations ([queue](../../apps/control-plane/src/modules/inference/inference.queue.ts#L26), [repository](../../apps/control-plane/src/modules/inference/inference.repository.ts#L9)). Token counts are estimated from character length ([queue](../../apps/control-plane/src/modules/inference/inference.queue.ts#L58)).

## Process-Local State

| State | Owner | Behavior |
|---|---|---|
| Worker connections and outstanding request correlations | `WorkerConnectionManager` maps ([source](../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L27)) | Lost on process restart; no shared connection directory |
| Inference queue and per-deployment run lock | `InferenceQueue` ([source](../../apps/control-plane/src/modules/inference/inference.queue.ts#L26)) | Bounded in memory; persisted rows are not replayed automatically |
| Rate-limit counters | Middleware map ([source](../../apps/control-plane/src/middleware/public-rate-limit.ts#L4)) | Per-process, reset on restart |
| Terminal history | Controller map ([source](../../apps/control-plane/src/modules/workers/worker.terminal.controller.ts#L11)) | Recent history held in process memory |
| Runtime handles | `RuntimeManager` maps ([source](../../workers/agent/src/runtime/runtime.manager.ts#L13)) | Worker process owns active handles |

## Failure Behavior

The worker reconnects with capped exponential delay ([WebSocket client](../../workers/agent/src/connection/worker.websocket.ts#L151)). The control plane times out correlated requests and marks active deployments failed when a worker socket closes ([connection manager](../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L13), [close handler](../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L261)). The inference queue makes at most two attempts per task; it is not durable across control-plane restarts. These are current behaviors, not failover guarantees.

## Related Documents, Limitations, Verification

Related: [system design](system-design.md), [sequences](sequence-diagrams.md), [database](../database/README.md), [API](../api/README.md). No persistent queue recovery, shared process state, runtime reconciliation, or automatic worker replacement was found. Flows verified against source calls and repository imports at baseline.