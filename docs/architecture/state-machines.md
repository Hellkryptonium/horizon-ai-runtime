# State Machines

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

Current status enums and transitions observed in services/repositories. Enum values do not imply that every transition is reachable.

## Worker

```mermaid
stateDiagram-v2
  [*] --> EnrollmentRequired
  EnrollmentRequired --> Registered: enrollment completed
  Registered --> Online: WebSocket hello or initial registration
  Online --> Online: heartbeat refresh
  Online --> Offline: socket close or stale heartbeat
  Offline --> Online: reconnect or heartbeat
  Online --> Revoked: owner revokes
  Offline --> Revoked: owner revokes
  Revoked --> [*]
  note right of Online
    BUSY is defined but no active transition sets it.
  end note
```

Source: [enum](../../apps/control-plane/src/db/schema.ts#L32), [worker service](../../apps/control-plane/src/modules/workers/worker.service.ts#L37), [monitor](../../apps/control-plane/src/modules/workers/worker.monitor.ts#L3).

## Deployment

```mermaid
stateDiagram-v2
  [*] --> PENDING: create row
  PENDING --> DEPLOYING: direct worker command sent
  DEPLOYING --> RUNNING: worker reports success
  DEPLOYING --> FAILED: send/runtime failure or disconnect
  RUNNING --> STOPPING: stop request
  STOPPING --> STOPPED: worker stop succeeds
  STOPPING --> FAILED: stop fails or connection closes
  STOPPED --> DEPLOYING: restart
  FAILED --> DEPLOYING: restart
  note right of PENDING
    SCHEDULED exists but the normal create path does not use it.
  end note
```

Source: [enum](../../apps/control-plane/src/db/schema.ts#L102), [service](../../apps/control-plane/src/modules/deployments/deployments.service.ts#L31), [repository](../../apps/control-plane/src/modules/deployments/deployments.repository.ts#L33). The poll/ack path is separate from direct WebSocket dispatch; see [deployment module](../backend/modules/deployments.md).

## Marketplace and Inference

```mermaid
stateDiagram-v2
  state ConnectionRequest {
    [*] --> REQUESTED
    REQUESTED --> ACCEPTED: provider decision
    REQUESTED --> REJECTED: provider decision
    REQUESTED --> CANCELLED: requester decision
    REQUESTED --> EXPIRED: expiry sweep
  }
  state DeploymentRequest {
    [*] --> REQUESTED
    REQUESTED --> ACCEPTED: provider accepts
    REQUESTED --> REJECTED: provider rejects
    REQUESTED --> CANCELLED: requester cancels
    REQUESTED --> EXPIRED: expiry sweep
    ACCEPTED --> DEPLOYING: deployment created
    ACCEPTED --> FAILED: deployment creation fails
    DEPLOYING --> RUNNING: deployment status mirrored
    DEPLOYING --> FAILED: deployment fails
    DEPLOYING --> STOPPED: deployment stops
  }
```

Inference status sequence is `QUEUED -> RUNNING -> SUCCEEDED | FAILED | TIMED_OUT`, implemented around an in-memory queue ([queue](../../apps/control-plane/src/modules/inference/inference.queue.ts#L46), [enum](../../apps/control-plane/src/db/schema.ts#L149)).

## Limitations and Related Documents

Worker `BUSY` is not set by the current lifecycle. Deployment polling uses `SCHEDULED`, while create dispatches directly. Marketplace transitions are split across operations. See [sequence diagrams](sequence-diagrams.md), [backend modules](../backend/README.md), [project debt](../project/technical-debt.md). Transitions were derived from enum declarations and update call sites; dedicated transition coverage is limited.