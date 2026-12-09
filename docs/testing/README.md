# Testing

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Suites

| Area | Runner/command | Coverage |
|---|---|---|
| Control plane | Vitest: `npm test --prefix apps/control-plane` | Auth, API keys, deployments, models, scheduler, workers |
| Worker | Node test runner through tsx: `npm test --prefix workers/agent` | Hardware, registration, identity, WebSocket, polling, terminal, runtime adapters |
| Web | No test script | No tracked web tests |
| Sentiment sample | No test suite found | No tracked Python API/container tests |

Audit-time run: control plane 12 files / 80 tests passed; worker 43 tests passed. These are unit/route tests using fakes where appropriate, not a full deployment integration test.

## Test File Inventory

Control-plane tests: `middleware/auth.test.ts`; module tests in `api-keys`, `auth`, `deployments`, `models`, `scheduler`, and `workers` (`enrollment.service.test.ts`, `worker.connection-manager.test.ts`, `worker.provisioning.service.test.ts`, `worker.routes.test.ts`). Worker tests: connection/WebSocket, deployment handler/poller, hardware, identity, registration, terminal commands, fake/Docker/Ollama/runtime manager adapters.

Exact files can be discovered by `**/*.test.ts`; package scripts and test commands are defined in [control-plane manifest](../../apps/control-plane/package.json#L5) and [worker manifest](../../workers/agent/package.json#L5).

## Coverage Gaps and Related

No dedicated tests were found for marketplace, inference queue durability, replica concurrency, migrations against a real DB, web UI workflows, or Python endpoints. No CI workflow runs these suites. Related: [implementation status](../overview/implementation-status.md), [technical debt](../project/technical-debt.md), [local development](../infrastructure/local-development.md).