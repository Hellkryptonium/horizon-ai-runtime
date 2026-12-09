# Worker Protocol

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Message Shape

Control-plane and worker communicate with JSON messages containing `type`, `version: 1`, `requestId`, `workerId`, and `payload` ([control-plane schemas](../../apps/control-plane/src/modules/workers/worker.protocol.ts#L1), [client](../../workers/agent/src/connection/worker.websocket.ts#L16)).

| Direction | Message families |
|---|---|
| Worker → control plane | `worker.hello`, `worker.pong`, `deployment.result`, `deployment.stop.result`, `inference.result`, `provisioning.result`, `terminal.result` |
| Control plane → worker | `worker.ping`, `deployment.command`, `deployment.stop`, `inference.command`, provisioning operations, `terminal.command` |

Provisioning operations are `runtime.health`, `runtime.install`, `model.status`, and `model.pull`; schemas validate operation and result payloads ([protocol](../../apps/control-plane/src/modules/workers/worker.protocol.ts#L5)). Correlation uses `requestId`; request maps and timeout behavior are in [connection manager](../../apps/control-plane/src/modules/workers/worker.connection-manager.ts#L101).

## Client Functions and Errors

`createWorkerWebSocketClient(config, workerId, credential, hardwareName, WebSocketImpl?, callbacks...)` returns `start(): Promise<void>`, `stop(): void`, and `isConnected?(): boolean` ([client](../../workers/agent/src/connection/worker.websocket.ts#L49)). It sends hello on open, validates worker ID/version, dispatches recognized commands to callbacks, returns correlated results, and reconnects with capped exponential backoff.

Malformed JSON/message or mismatched worker ID closes the connection. Callback failures are returned as failed result messages. The control-plane manager times out outstanding inference/provisioning/stop/terminal calls after its configured constant.

## Limitations and Related

Protocol version is fixed at 1; no version negotiation or compatibility matrix is implemented. HTTP pending deployment polling exists separately and is not wired into the worker startup flow. Related: [API](../api/README.md), [lifecycle](lifecycle.md), [backend workers](../backend/modules/workers.md).