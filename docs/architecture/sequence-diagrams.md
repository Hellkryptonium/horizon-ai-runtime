# Sequence Diagrams

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

The diagrams describe implemented paths only. Credential values and storage details are deliberately omitted. `deployment.command` reflects the direct-worker path; scheduler selection is not part of it.

## Worker Enrollment and Connection

```mermaid
sequenceDiagram
  actor User
  participant Web as Next.js
  participant CP as Control Plane
  participant DB as PostgreSQL
  participant Agent as Worker Agent

  User->>Web: Request enrollment
  Web->>CP: POST /api/workers/enrollment
  CP->>DB: Create short-lived enrollment state
  CP-->>Web: Enrollment material and expiry
  Agent->>Agent: Detect hardware and resolve local identity
  Agent->>CP: POST /api/workers/enroll with hardware
  CP->>DB: Consume enrollment and create or update worker
  CP-->>Agent: Worker identity and connection material
  Agent->>CP: WebSocket /ws/worker
  CP->>DB: Resolve worker identity
  Agent->>CP: worker.hello
  CP->>DB: Mark connection online
  CP-->>Agent: worker.hello_ack
  loop Heartbeat interval
    Agent->>CP: POST /api/workers/:id/heartbeat
    CP->>DB: Update resource snapshot and heartbeat time
  end
```

Source: [enrollment](../../apps/control-plane/src/modules/workers/enrollment.service.ts#L22), [routes](../../apps/control-plane/src/modules/workers/worker.routes.ts#L29), [registration](../../workers/agent/src/registration/register.ts#L17), [connection manager](../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L62), [heartbeat](../../workers/agent/src/heartbeat/heartbeat.ts#L25).

## Session and API Authentication

```mermaid
sequenceDiagram
  actor Client
  participant CP as Control Plane
  participant Auth as Auth services
  participant DB as PostgreSQL

  Client->>CP: POST /api/auth/login
  CP->>Auth: Validate account input
  Auth->>DB: Find account and establish session
  CP-->>Client: User response and session cookie
  Client->>CP: Authenticated dashboard request
  CP->>Auth: Validate session
  Auth->>DB: Resolve session and account
  CP-->>Client: Route response

  Client->>CP: POST /api/keys
  CP->>DB: Create API-key record
  CP-->>Client: New API key, shown once
  Client->>CP: POST /v1/chat/completions with Bearer key
  CP->>Auth: Validate API key
  Auth->>DB: Resolve key owner and validity
  CP-->>Client: Continue as authenticated API user
```

Source: [auth routes](../../apps/control-plane/src/modules/auth/auth.routes.ts#L8), [auth service](../../apps/control-plane/src/modules/auth/auth.service.ts#L20), [API-key routes](../../apps/control-plane/src/modules/api-keys/api-keys.routes.ts#L11), [API-key middleware](../../apps/control-plane/src/modules/api-keys/api-keys.middleware.ts#L5).

## Model Deployment

```mermaid
sequenceDiagram
  actor User
  participant Web as Next.js
  participant CP as Control Plane
  participant DB as PostgreSQL
  participant Agent as Worker Agent
  participant Runtime as Ollama or existing FastAPI

  User->>Web: Choose model and worker
  Web->>CP: POST /api/deployments with modelId and workerId
  CP->>DB: Read model and worker, then create PENDING deployment
  CP->>Agent: deployment.command over WebSocket
  CP->>DB: Set DEPLOYING
  Agent->>Runtime: Prepare/start or wait for HTTP health
  Runtime-->>Agent: Runtime readiness/result
  Agent-->>CP: deployment.result
  CP->>DB: Set RUNNING or FAILED
  CP-->>Web: Deployment response
  Note over CP: SchedulerService is not called by this create path.
  Note over Agent,Runtime: Docker adapter does not launch a container.
```

Source: [deployment service](../../apps/control-plane/src/modules/deployments/deployments.service.ts#L31), [result handling](../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L220), [Docker adapter](../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L38).

## Inference Execution

```mermaid
sequenceDiagram
  actor Client
  participant CP as Control Plane
  participant Queue as In-memory inference queue
  participant DB as PostgreSQL
  participant Agent as Worker Agent
  participant Runtime as Ollama or FastAPI

  Client->>CP: POST deployment inference or chat completion
  CP->>CP: Validate request and deployment access
  CP->>Queue: Enqueue by deployment ID
  Queue->>DB: Persist request as QUEUED
  Queue->>DB: Set RUNNING
  Queue->>Agent: inference.command over WebSocket
  Agent->>Runtime: Non-streaming inference request
  Runtime-->>Agent: Response
  Agent-->>CP: inference.result
  CP->>DB: Persist terminal status and estimated usage
  CP-->>Client: JSON response
  Note over Queue: Maximum depth 100, two attempts, process-local queue.
```

Source: [queue](../../apps/control-plane/src/modules/inference/inference.queue.ts#L26), [connection manager](../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L101), [runtime manager](../../workers/agent/src/runtime/runtime.manager.ts#L70).

## Marketplace Workflow

```mermaid
sequenceDiagram
  actor Requester
  actor Provider
  participant CP as Control Plane
  participant DB as PostgreSQL
  participant Agent as Provider Worker

  Requester->>CP: List available marketplace workers
  Requester->>CP: Create connection request
  CP->>DB: Create REQUESTED connection with expiry
  Provider->>CP: Accept connection request
  CP->>DB: Set connection ACCEPTED
  Requester->>CP: Create deployment request
  CP->>DB: Create REQUESTED deployment request
  Provider->>CP: Accept deployment request
  CP->>DB: Set request ACCEPTED
  CP->>CP: Call DeploymentService for provider worker
  CP->>Agent: deployment.command
  CP->>DB: Associate deployment and set request DEPLOYING
  Note over CP,DB: This uses direct worker placement, not automatic scheduling.
```

Source: [marketplace service](../../apps/control-plane/src/modules/marketplace/marketplace.service.ts#L32), [approval path](../../apps/control-plane/src/modules/marketplace/marketplace.service.ts#L88), [deployment service](../../apps/control-plane/src/modules/deployments/deployments.service.ts#L31).

## Limitations and Related Documents

Worker enrollment uses HTTP; ongoing commands use WebSocket. The diagrams omit secret material and do not claim automatic failover, durable queue replay, or managed container startup. Related: [system design](system-design.md), [state machines](state-machines.md), [API](../api/README.md).

## Verification

Five Mermaid sequence blocks were checked for statement-separator semicolons and declared message participants. This is a structural check, not a full Mermaid renderer pass.