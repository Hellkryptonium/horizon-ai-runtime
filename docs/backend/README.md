# Backend

Scope: `apps/control-plane`, its Express startup/composition, module boundaries, shared persistence, and tests.

## Structure

```text
apps/control-plane/src/
├── app.ts, server.ts
├── config/env.ts
├── db/client.ts, index.ts, ownership-audit.ts, schema.ts
├── middleware/auth.ts (+ test), cors.ts, error-handler.ts,
│   public-rate-limit.ts, request-context.ts
├── modules/
│   ├── api-keys/ auth/ deployments/ health/ inference/
│   ├── marketplace/ models/ scheduler/ workers/
└── scripts/
	├── audit-ownership.ts
	├── cleanup-orphan-deployments.ts
	├── cleanup-test-workers.ts
	├── reset-test-runtime.ts
	└── seed-runtime-models.ts
apps/control-plane/drizzle/    SQL migrations, snapshots, journal
```

`server.ts` constructs process services and the HTTP server; `app.ts` mounts route factories. Modules generally separate routes, controllers, services, repositories, and validators/types. The inference read router performs repository calls directly ([app](../../apps/control-plane/src/app.ts#L31), [server](../../apps/control-plane/src/server.ts#L11), [inference routes](../../apps/control-plane/src/modules/inference/inference.routes.ts#L16)).

## Shared File Responsibilities

| Source | Responsibility |
|---|---|
| `src/app.ts` | Dependency composition and route mounting |
| `src/server.ts` | Database initialization, WebSocket attachment, stale monitor, listener startup |
| `src/config/env.ts` | Zod environment validation |
| `src/db/client.ts`, `index.ts` | Neon/Drizzle client initialization/export |
| `src/db/schema.ts` | Drizzle table and enum declarations |
| `src/db/ownership-audit.ts` | Legacy ownership counts |
| `src/middleware/auth.ts` | Session-backed request identity middleware |
| `src/middleware/cors.ts` | Configured browser-origin handling |
| `src/middleware/error-handler.ts` | JSON parse and generic error responses |
| `src/middleware/public-rate-limit.ts` | In-process request counter for public chat endpoint |
| `src/middleware/request-context.ts` | Request ID propagation |
| `src/scripts/audit-ownership.ts` | Run ownership audit |
| `src/scripts/cleanup-orphan-deployments.ts` | Development cleanup utility |
| `src/scripts/cleanup-test-workers.ts` | Development test-worker cleanup |
| `src/scripts/reset-test-runtime.ts` | Development test-runtime reset |
| `src/scripts/seed-runtime-models.ts` | Seed sample runtime model metadata |

## Modules

| Module | Responsibility | Reference |
|---|---|---|
| API keys | User-owned integration keys and inference authentication | [api-keys](modules/api-keys.md) |
| Auth | Accounts, sessions, account operations | [auth](modules/auth.md) |
| Deployments | Explicit-worker deployment lifecycle and worker commands | [deployments](modules/deployments.md) |
| Health | Static control-plane health response | [health](modules/health.md) |
| Inference | Queue, request/usage history, replica query | [inference](modules/inference.md) |
| Marketplace | Worker connections and provider-approved deployment requests | [marketplace](modules/marketplace.md) |
| Models | Model metadata validation and persistence | [models](modules/models.md) |
| Scheduler | Deterministic resource matching | [scheduler](modules/scheduler.md) |
| Workers | Enrollment, registry, heartbeat, WebSocket, provisioning, terminal | [workers](modules/workers.md) |

## Dependencies and Configuration

| Package | Installed version | Purpose |
|---|---:|---|
| `express` | 4.22.3 | HTTP routes and middleware |
| `drizzle-orm` | 0.38.4 | PostgreSQL query/schema layer |
| `@neondatabase/serverless` | 0.10.4 | Neon database transport |
| `zod` | 3.25.76 | Request/environment validation |
| `ws` | 8.22.0 | Worker WebSocket server |
| `dotenv` | 16.6.1 | Local environment loading |
| TypeScript / tsx | 5.9.3 / 4.23.15 | Compile and run TypeScript |
| Vitest / Supertest | 3.2.7 / 7.3.0 | Unit and HTTP route tests |
| Drizzle Kit | 0.30.6 | Migration generation/application |

Manifest: [package.json](../../apps/control-plane/package.json#L1). Environment variable names: `DATABASE_URL`, `PORT`, `NODE_ENV`, `WEB_ORIGINS`, `PUBLIC_API_URL` ([env schema](../../apps/control-plane/src/config/env.ts#L5)); values are intentionally omitted.

## Integration and Persistence

The control plane is the only PostgreSQL client. Drizzle schema and migration references are in [database docs](../database/README.md). HTTP and WebSocket contracts are indexed in [API docs](../api/README.md). General identity flow is described in [architecture sequences](../architecture/sequence-diagrams.md); security-sensitive implementation details are not repeated here.

## Errors, Tests, and Limitations

Controllers validate input and map domain errors to HTTP responses; unexpected errors pass to the shared handler ([error handler](../../apps/control-plane/src/middleware/error-handler.ts#L1)). Tests use Vitest and Supertest; see [test inventory](../testing/README.md). Process-local connection and inference state, standalone scheduler integration, deployment transition gaps, and absent failover are covered in [technical debt](../project/technical-debt.md).

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f` (2026-12-09).