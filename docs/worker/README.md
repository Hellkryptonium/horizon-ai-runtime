# Worker Agent

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

`workers/agent` is a Node.js/TypeScript process that discovers hardware, enrolls with the control plane, sends heartbeats, receives WebSocket commands, and delegates to runtime adapters. It does not connect to PostgreSQL.

## Source Directory Map

| Path | Responsibility |
|---|---|
| `src/index.ts` | Startup composition and shutdown |
| `src/config.ts` | Environment/CLI parsing and defaults |
| `src/hardware/detect.ts`, `detect.test.ts` | Static/dynamic resource detection and normalization |
| `src/identity/identity.ts`, `identity.test.ts` | Local worker identity lifecycle |
| `src/registration/register.ts`, `register.test.ts` | HTTP enrollment client |
| `src/heartbeat/heartbeat.ts` | Resource heartbeat request and timer |
| `src/connection/worker.websocket.ts`, `.test.ts` | WebSocket connection, reconnect, commands/results |
| `src/deployment/handler.ts`, `.test.ts` | Deployment/inference/stop request adaptation |
| `src/deployment/poller.ts`, `.test.ts` | HTTP pending-deployment polling path; not used by current startup |
| `src/deployment/types.ts` | Worker command types |
| `src/runtime/runtime.types.ts`, `runtime.adapter.ts` | Runtime adapter/request/handle interfaces |
| `src/runtime/runtime.manager.ts`, `.test.ts` | Adapter lifecycle and runtime handle maps |
| `src/runtime/runtime.registry.ts` | Named adapter/provisioner registration |
| `src/runtime/ollama.runtime.ts`, `.test.ts` | Ollama health, start, inference, stop |
| `src/runtime/ollama.provisioner.ts`, `.test.ts` | Ollama install/model provisioning |
| `src/runtime/docker-fastapi.runtime.ts`, `.test.ts` | Existing FastAPI service adapter |
| `src/runtime/docker.manager.ts`, `.test.ts` | Docker CLI helper, disconnected from active adapter composition |
| `src/runtime/fake.runtime.ts`, `.test.ts` | In-memory runtime for tests/demo |
| `src/runtime/provisioning.types.ts`, `runtime.errors.ts` | Provisioning contracts and runtime errors |
| `src/terminal/commands.ts`, `.test.ts`, `repl.ts` | Constrained local/remote command interface |
| `src/scripts/reset-identity.ts` | Local development identity reset |

## Runtime and Configuration

The runtime contract is `prepare`, `start`, `stop`, `isRunning`, `infer`, and optional `health` ([runtime types](../../workers/agent/src/runtime/runtime.types.ts#L20)). Registry names are `fake`, `ollama`, and `docker-fastapi` ([startup](../../workers/agent/src/index.ts#L50)). Runtime-specific details: [runtime index](runtimes/README.md).

Environment variable names include `CONTROL_PLANE_URL`, `WORKER_NAME`, `WORKER_ENROLLMENT_TOKEN`, `HEARTBEAT_INTERVAL_MS`, `OLLAMA_BASE_URL`, `OLLAMA_REQUEST_TIMEOUT_MS`, `DOCKER_REQUEST_TIMEOUT_MS`, `DOCKER_RUNTIME_HOST`, `DOCKER_FASTAPI_URL`, `DOCKER_APPROVED_IMAGES`, and `OLLAMA_MODEL_ID` ([config](../../workers/agent/src/config.ts#L31), [handler](../../workers/agent/src/deployment/handler.ts#L10)). Values are omitted.

## Dependencies, Tests, Limitations

Runtime dependencies: `ws` 8.22.0 and dotenv 16.6.1. Tooling: TypeScript 5.9.3 and tsx 4.23.15 ([manifest](../../workers/agent/package.json#L1)). Tests use Node's test runner through tsx; 43 passed during audit. GPU detection is Windows-specific; connections and runtime handles are process-local; Docker orchestration is not active. Related: [worker lifecycle](lifecycle.md), [hardware discovery](hardware.md), [protocol](protocol.md), [infrastructure](../infrastructure/README.md).