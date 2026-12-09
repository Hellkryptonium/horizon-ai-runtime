# Scheduler Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source Structure

| File under `apps/control-plane/src/modules/scheduler/` | Responsibility |
|---|---|
| `scheduler.routes.ts` | `/select` route factory |
| `scheduler.controller.ts` | Request parsing and result/error mapping |
| `scheduler.service.ts` | Compatibility filtering and deterministic ranking |
| `scheduler.types.ts` | Zod request schema and worker projection |
| `scheduler.service.test.ts` | Compatibility and ranking tests |

## Contract and Algorithm

`POST /api/scheduler/select` accepts optional minimum CPU/RAM, GPU/VRAM, architecture, and OS fields, with at least one actual requirement ([schema](../../../apps/control-plane/src/modules/scheduler/scheduler.types.ts#L5)). Result returns a selected worker's public resource fields; no compatible worker maps to 409 ([controller](../../../apps/control-plane/src/modules/scheduler/scheduler.controller.ts#L10)).

`scheduleWorkload(requirements): Promise<SchedulableWorker>` fetches workers, filters by ONLINE and every supplied constraint, sorts candidates, then returns the first or throws `NoCompatibleWorkerError` ([service](../../../apps/control-plane/src/modules/scheduler/scheduler.service.ts#L15)). Ranking: available RAM descending, VRAM descending with null last, CPU cores descending, ID ascending. Complexity is O(n log n) for n workers due to sort; filtering is O(n).

## Dependencies, Errors, Tests, Limitations

Uses only `WorkerRepository.listWorkers` and shared Express/Zod types. It has no writes or external integrations. Tests cover each compatibility constraint, deterministic tie-breaks, offline/busy rejection, and no-match input ([tests](../../../apps/control-plane/src/modules/scheduler/scheduler.service.test.ts)). Deployment creation does not call this service today; integration status is in [deployments](deployments.md).

Related: [deployment](deployments.md), [API](../../api/README.md), [implementation status](../../overview/implementation-status.md).