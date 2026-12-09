# Database Tables

Scope: public-safe table grouping and relationships for the 12 Drizzle tables in [`schema.ts`](../../../apps/control-plane/src/db/schema.ts#L1). Sensitive access-control columns and their storage semantics are omitted.

| Document | Tables |
|---|---|
| [Account and identity](access-and-identity.md) | users, sessions, worker_enrollments, api_keys |
| [Workers and models](workers-and-models.md) | workers, models |
| [Deployments and replicas](deployments-and-replicas.md) | deployments, deployment_replicas |
| [Marketplace requests](marketplace-requests.md) | connection_requests, deployment_requests |
| [Inference records](inference-records.md) | inference_requests, inference_usage |

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`. Related: [database index](../README.md), [migrations](../migrations.md).