# Trust Boundaries

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

Show which processes exchange data and which component owns persistence. Sensitive authorization assessments and storage implementation details are not included.

## Boundary Map

```mermaid
flowchart LR
  Browser[Browser]
  Web[Next.js application]
  CP[Express control plane]
  DB[(Neon PostgreSQL)]
  Agent[Worker agent]
  Runtime[Worker-local runtime]
  Sample[Sentiment sample service]

  Browser -->|HTTP| Web
  Browser -->|JSON API| CP
  Agent -->|Enrollment and heartbeat HTTP| CP
  Agent <-->|Worker WebSocket protocol| CP
  CP -->|Database operations| DB
  Agent -->|Local HTTP calls| Runtime
  Sample -. Optional separately started service .-> Runtime
```

## Principals and Integrations

The browser UI communicates with the control plane. The control plane is the database client and exposes session-based application APIs plus API-key-based inference APIs ([app composition](../../apps/control-plane/src/app.ts#L50), [API client](../../apps/web/lib/api/client.ts#L8)). Workers communicate with the control plane over HTTP and WebSocket; worker commands are structured protocol messages ([worker protocol](../../apps/control-plane/src/modules/workers/worker.protocol.ts#L1)). Runtime APIs are local to the worker ([Ollama](../../workers/agent/src/runtime/ollama.runtime.ts#L28), [FastAPI adapter](../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L82)).

The project describes a trusted team-controlled worker network, not an open untrusted-worker platform ([README](../../README.md#L298)). The control plane is a modular monolith; deployment-specific transport termination and host isolation are operator responsibilities and are not represented by committed production manifests.

## Limitations and Related Documents

This document intentionally excludes credential handling/storage details and unresolved security findings. See [system design](../architecture/system-design.md), [data flow](../architecture/data-flow.md), and [API overview](../api/README.md).

## Verification

Process and transport paths were checked against app startup, route mounting, protocol definitions, and worker runtime composition at the source baseline.