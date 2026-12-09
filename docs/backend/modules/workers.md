# Workers Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source Structure

Coordinates worker registry, enrollment, resource updates, stale detection, WebSocket protocol, provisioning, and constrained terminal operations.

| File under `apps/control-plane/src/modules/workers/` | Responsibility |
|---|---|
| `worker.routes.ts` | Router factory and endpoint wiring |
| `worker.controller.ts` | Enrollment, list, heartbeat, revoke responses |
| `worker.service.ts` | Registration/resource/revoke business rules |
| `worker.repository.ts` | Drizzle worker reads/writes |
| `enrollment.service.ts` | Enrollment lifecycle and worker creation/update |
| `enrollment.repository.ts` | Enrollment persistence contract/adapter |
| `worker.connection-manager.ts` | WebSocket auth, connection map, command correlation, ping |
| `worker.protocol.ts` | Zod message unions and message factory |
| `worker.monitor.ts` | Periodic stale-worker scan |
| `worker.provisioning.controller.ts` | Runtime/model operation HTTP bridge |
| `worker.provisioning.service.ts` | Ownership/availability and WebSocket request bridge |
| `worker.terminal.controller.ts` | Command request, owner check, in-memory history |
| `enrollment.service.test.ts` | Enrollment behavior tests |
| `worker.connection-manager.test.ts` | WebSocket lifecycle tests |
| `worker.provisioning.service.test.ts` | Provisioning service tests |
| `worker.routes.test.ts` | Worker HTTP route tests |

## API and Functions

Routes include enrollment creation/consumption, worker list/revoke, heartbeat, pending deployments/acknowledgment, runtime health/install, model status/pull, terminal execution/history ([routes](../../../apps/control-plane/src/modules/workers/worker.routes.ts#L18)). Detailed paths are in [API reference](../../api/README.md).

`WorkerService` provides `registerWorker(input)`, `listWorkers(userId?)`, `heartbeat(workerId,input)`, `markStaleWorkers(now?,staleAfterMs?)`, and `revokeWorker(workerId,userId)` ([service](../../../apps/control-plane/src/modules/workers/worker.service.ts#L37)). Registration requires CPU, RAM, architecture, OS and bounded available RAM; heartbeat updates available RAM and optional GPU/VRAM.

| Signature | Return | Side effect |
|---|---|---|
| `registerWorker(input: WorkerRegistration): Promise<Worker>` | Created worker | Persists initial resources and online state |
| `listWorkers(userId?: string): Promise<Worker[]>` | All or owner-scoped rows | Repository read |
| `heartbeat(workerId: string, input: WorkerHeartbeat): Promise<Worker \| undefined>` | Updated worker or undefined | Updates resource snapshot and timestamp |
| `markStaleWorkers(now?, staleAfterMs?): Promise<Worker[]>` | Rows transitioned offline | Applies cutoff based on supplied time/threshold |
| `revokeWorker(workerId, userId): Promise<Worker \| undefined>` | Revoked worker or undefined | Rejects if active deployments exist |

`WorkerConnectionManager` attaches to the HTTP server, authenticates the socket, stores a process-local connection, sends correlated deployment/inference/stop/provisioning/terminal commands, handles results, and marks active deployments failed on disconnect ([manager](../../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L27)). Its public operations include `attach(server)`, `sendToWorker(workerId,message)`, `requestInference(...)`, `requestDeploymentStop(...)`, `requestProvisioning(...)`, `requestTerminalCommand(...)`, `isWorkerConnected(workerId)`, and `close()`.

## Dependencies, Side Effects, Errors

Uses shared Express, Zod, Drizzle, Node crypto, `ws`, worker/deployment repositories. External integration is the worker WebSocket. The stale monitor runs every 10 seconds with a 30-second stale threshold by default ([monitor](../../../apps/control-plane/src/modules/workers/worker.monitor.ts#L3)); connection manager pings every 15 seconds and request operations time out after 60 seconds ([manager](../../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L11)). Provisioning supports runtime health/install and model list/pull; the terminal accepts a constrained command language executed by the agent.

Errors include invalid enrollment, ownership conflict, missing/offline worker, active deployments on revoke, malformed protocol messages, and request timeouts. Unexpected repository/transport errors go through shared error middleware.

## Tests and Limitations

Tests: [routes](../../../apps/control-plane/src/modules/workers/worker.routes.test.ts), [connection manager](../../../apps/control-plane/src/modules/workers/worker.connection-manager.test.ts), [enrollment](../../../apps/control-plane/src/modules/workers/enrollment.service.test.ts), [provisioning](../../../apps/control-plane/src/modules/workers/worker.provisioning.service.test.ts). Connection state and terminal history are process-local. Heartbeats update resource fields, but do not report CPU utilization or active workload metrics. See [worker docs](../../worker/README.md), [API](../../api/README.md), [protocol](../../worker/protocol.md).