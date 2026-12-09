# Workers and Models Tables

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope

`workers` stores status, CPU/RAM/GPU/OS/architecture resource metadata, heartbeat and lifecycle timestamps. `models` stores catalog metadata including runtime, format, model ID, size/resource requirements, architecture, context, and optional download location ([worker reporting schema](../../../apps/control-plane/src/modules/workers/worker.service.ts#L6), [model schema](../../../apps/control-plane/src/db/schema.ts#L84)). Sensitive access-control fields are not enumerated.

## Relationships and Use

Workers can be associated with an owner and are referenced by deployments, replicas, and marketplace requests. Models are referenced by deployments and marketplace deployment requests. Worker repository handles register/list/get/resource/revoke operations; model repository handles CRUD ([worker repo](../../../apps/control-plane/src/modules/workers/worker.repository.ts#L15), [model repo](../../../apps/control-plane/src/modules/models/models.repository.ts#L7)).

## Limitations and Verification

Hardware values are reported by agents and are not independently verified. GPU detection is currently platform-limited. No jobs or resource-usage history table exists. Source schema relationships verified at baseline.