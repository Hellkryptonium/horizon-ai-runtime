# System Design

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

Describe actual process composition and integration boundaries. Dashed diagram nodes are disconnected or absent.

## Architecture

```mermaid
flowchart LR
  Browser[Browser]
  Web[Next.js web]
  CP[Express control plane]
  DB[(Neon PostgreSQL via Drizzle)]
  Agent[TypeScript worker agent]
  Ollama[Local Ollama API]
  FastAPI[Existing local FastAPI endpoint]
  Sample[Sentiment FastAPI sample]
  Docker[Docker CLI helper disconnected]
  Llama[llama.cpp and GGUF planned]
  Jobs[Jobs and credit ledger absent]

  Browser -->|HTTP pages| Web
  Browser -->|JSON HTTP, session/API client| CP
  CP -->|Neon HTTP driver| DB
  Agent -->|HTTP enrollment and heartbeat| CP
  Agent <-->|WebSocket commands and results| CP
  Agent -->|HTTP| Ollama
  Agent -->|HTTP health and predict| FastAPI
  Sample -. manual container and local endpoint .-> FastAPI
  Docker -. not composed by worker startup .-> Agent
  Llama -. not registered .-> Agent
  Jobs -. absent .-> CP
```

## Composition

The web app is a Next.js Pages Router application with React Query and a session gate ([`_app.tsx`](../../apps/web/pages/_app.tsx#L1)); its API client calls Express directly ([client](../../apps/web/lib/api/client.ts#L8)). Express is composed by `createApp`, while `server.ts` constructs the worker connection manager, stale monitor, database client, and HTTP server ([app](../../apps/control-plane/src/app.ts#L31), [server](../../apps/control-plane/src/server.ts#L11)). The control plane uses Drizzle with Neon HTTP ([database client](../../apps/control-plane/src/db/client.ts#L1)).

Worker startup initializes hardware reporting, runtime registry, WebSocket, heartbeat, and optional terminal REPL ([worker index](../../workers/agent/src/index.ts#L35)). The runtime registry currently contains `fake`, `ollama`, and `docker-fastapi` ([composition](../../workers/agent/src/index.ts#L50)).

## Runtime Integrations

| Integration | Actual behavior |
|---|---|
| Ollama | Uses `/api/version`, `/api/tags`, and `/api/generate`; inference is non-streaming ([adapter](../../workers/agent/src/runtime/ollama.runtime.ts#L28)). |
| Docker FastAPI | Validates configured image ID, waits for `/health`, posts prompt text to `/predict`; no container start/stop ([adapter](../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L38)). |
| Docker CLI helper | Builds restricted argument arrays and invokes Docker, but active `index.ts` does not instantiate it ([helper](../../workers/agent/src/runtime/docker.manager.ts#L37)). |
| Sentiment sample | Separate FastAPI service; its container is manually started and runs a CPU Transformers pipeline ([sample](../../docker/ml-sentiment/app.py#L1), [Dockerfile](../../docker/ml-sentiment/Dockerfile#L1)). |
| llama.cpp/GGUF | Root README target only; no active adapter or dependency ([README](../../README.md#L771)). |

## Protocol and State

Browser APIs use JSON HTTP. The worker uses HTTP enrollment/heartbeat and a versioned JSON WebSocket protocol. PostgreSQL holds durable metadata and inference records; live WebSocket connections, pending request maps, queue state, rate counters, terminal history, and runtime handles are process-local. See [data flow](data-flow.md).

## Deployment Assumptions

The control plane listens on `0.0.0.0`; its code defaults to port 3000 ([server](../../apps/control-plane/src/server.ts#L28)). Each JS package has its own manifest. No app deployment manifest, compose file, CI workflow, hosting target, or production topology is tracked. Local development requires the operator to provide database configuration and reachable runtime services; names are listed in [infrastructure configuration](../infrastructure/configuration.md).

Authentication mechanisms are described at a high level in [trust boundaries](../security/trust-boundaries.md); this document does not include credential-storage implementation or security-review findings.

## Limitations and Related Documents

Deployment creation uses an explicit worker and does not invoke the scheduler. Automatic failover, managed Docker lifecycle, jobs, credits, and llama.cpp are absent. Related: [backend](../backend/README.md), [worker](../worker/README.md), [API](../api/README.md), [database](../database/README.md). Verified against app startup, imports, registry composition, and migrations at baseline.