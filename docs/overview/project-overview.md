# Project Overview

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Purpose and Scope

Describe the project as implemented at the baseline. Product goals in the root README are not treated as shipped functionality unless code supports them.

## Problem and Objectives

Horizon aims to let developers route inference to compute contributed by participating machines. The implemented system registers workers, records resource metadata, accepts model/deployment metadata, and relays commands through a control plane. The motivating proposal is in the [root README](../../README.md#L1).

The current objectives achieved or partially achieved are worker onboarding, account-facing dashboard, a resource-aware selection service, direct-worker deployments, and non-streaming inference through supported local runtimes. No performance, cost, reliability, or production-readiness claim is established by this repository.

## Components

| Component | Responsibility | Source |
|---|---|---|
| Web | Next.js dashboard and public pages; calls control-plane HTTP APIs | [`_app.tsx`](../../apps/web/pages/_app.tsx#L1), [client](../../apps/web/lib/api/client.ts#L1) |
| Control plane | Express modular monolith; auth, worker registry, models, deployments, inference, marketplace | [app composition](../../apps/control-plane/src/app.ts#L31), [server](../../apps/control-plane/src/server.ts#L11) |
| Database | PostgreSQL via Neon and Drizzle; schema plus 14 migrations | [client](../../apps/control-plane/src/db/client.ts#L1), [schema](../../apps/control-plane/src/db/schema.ts#L13) |
| Worker | Node.js/TypeScript enrollment, hardware reporting, WebSocket, heartbeat, runtime dispatch | [startup](../../workers/agent/src/index.ts#L35) |
| Ollama | Local model health, preparation, non-streaming generation | [adapter](../../workers/agent/src/runtime/ollama.runtime.ts#L53) |
| Docker FastAPI | HTTP adapter for an existing local FastAPI service; does not launch containers | [adapter](../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L38) |
| Sentiment sample | FastAPI classification service packaged as a Docker image | [app](../../docker/ml-sentiment/app.py#L1), [Dockerfile](../../docker/ml-sentiment/Dockerfile#L1) |

See [system design](../architecture/system-design.md) for relationships and [component indexes](../README.md) for the documentation map.

## Technology

Installed top-level package versions observed during the audit:

| Area | Dependencies |
|---|---|
| Web | Next 14.2.21; React/React DOM 18.3.1; TanStack Query 5.104.0; React Hook Form 7.89.0; Zustand 5.0.15; lucide-react 0.468.0 |
| Control plane | Express 4.22.3; Drizzle ORM 0.38.4; Neon serverless 0.10.4; Zod 3.25.76; `ws` 8.22.0; dotenv 16.6.1 |
| JS tooling | TypeScript 5.9.3; tsx 4.23.15; Vitest 3.2.7; Drizzle Kit 0.30.6; Supertest 7.3.0 |
| Worker | Node.js/TypeScript; `ws`, dotenv, tsx |
| Sentiment sample | Python 3.12 slim base; FastAPI 0.115.6; Pydantic 2.10.5; PyTorch 2.5.1; Transformers 4.48.1; Uvicorn 0.34.0 ([requirements](../../docker/ml-sentiment/requirements.txt#L1)) |

Manifests: [web](../../apps/web/package.json#L1), [control plane](../../apps/control-plane/package.json#L1), [worker](../../workers/agent/package.json#L1). Packages are independent npm projects; no shared workspace is tracked.

## Status

| Capability | Status |
|---|---|
| User sessions, worker enrollment, worker connection and heartbeats | Implemented |
| Resource-aware worker selection | Implemented as a standalone service/endpoint; deployment create does not invoke it |
| Ollama deployment and non-streaming inference | Implemented, subject to local model availability |
| Docker FastAPI integration | Partial; probes an existing HTTP service, no container lifecycle |
| GPU discovery | Partial; detector uses Windows-specific GPU discovery |
| llama.cpp, GGUF, DeepSeek 7B | Planned; no runtime adapter found |
| Automatic failover and redeployment | Planned; disconnect handling marks active deployments failed |
| Jobs, verified compute credits, payouts | Absent; credits screen is simulated |

The [implementation matrix](implementation-status.md) carries detailed evidence and tests.

## Platforms and Limitations

Worker OS normalization supports macOS, Windows, and Linux; GPU detection is currently Windows-only ([hardware detector](../../workers/agent/src/hardware/detect.ts#L29)). Ollama installation is implemented for Windows/winget and macOS/Homebrew ([provisioner](../../workers/agent/src/runtime/ollama.provisioner.ts#L70)). No production hosting target or deployment manifest is committed. See [infrastructure](../infrastructure/README.md) and [technical debt](../project/technical-debt.md).

## Related Documents

- [Implementation status](implementation-status.md)
- [System design](../architecture/system-design.md)
- [Worker](../worker/README.md)
- [Database](../database/README.md)

## Known Limitations and Verification

The root README is broader than implementation: it describes llama.cpp/DeepSeek, automatic scheduling/failover, jobs, resource accounting, and credits. The current schema has inference request/usage data but no jobs, resource-usage, or credit-ledger tables. Docker orchestration is absent from the active adapter. The dashboard's credits screen is mock data. Source/configuration inventory completed at baseline; control-plane tests passed 80/80 and worker tests 43/43; there are no web tests or CI workflows.