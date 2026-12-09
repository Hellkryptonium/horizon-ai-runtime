# Health Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source

The module is a single router file, `apps/control-plane/src/modules/health/health.routes.ts` ([source](../../../apps/control-plane/src/modules/health/health.routes.ts#L1)). It registers `GET /health` and returns `{ status: "ok", service: "horizon-control-plane" }` ([handler](../../../apps/control-plane/src/modules/health/health.routes.ts#L5)).

## Behavior and Dependencies

The route is static and does not query the database, worker connections, or runtime services. It depends only on Express and is mounted by the application composition ([app](../../../apps/control-plane/src/app.ts#L53)).

## Errors, Tests, Limitations

There is no module-specific test file. The endpoint does not express dependency readiness. Related: [API](../../api/README.md), [backend](../README.md), [infrastructure](../../infrastructure/README.md). Source behavior verified at baseline; no readiness probe claim is made.