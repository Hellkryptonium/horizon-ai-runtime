# Database

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

The control plane owns PostgreSQL access through Neon serverless and Drizzle. Worker agents do not connect to PostgreSQL ([client](../../apps/control-plane/src/db/client.ts#L1)). The schema source is [`schema.ts`](../../apps/control-plane/src/db/schema.ts#L1); changes use Drizzle migrations.

## Table Groups

| Group document | Tables covered |
|---|---|
| [Account and access entities](tables/access-and-identity.md) | users, sessions, worker enrollments, API keys |
| [Workers and models](tables/workers-and-models.md) | workers, models |
| [Deployments and replicas](tables/deployments-and-replicas.md) | deployments, deployment replicas |
| [Marketplace requests](tables/marketplace-requests.md) | connection requests, deployment requests |
| [Inference records](tables/inference-records.md) | inference requests, inference usage |

This covers all 12 tables declared in the schema. Security-sensitive column semantics are intentionally omitted from this public reference; the schema file remains authoritative.

## Relationships and Indexes

Users own account sessions, enrollment records, API-key records, and deployments. Workers are related to an owner and participate in deployment and marketplace records. Deployments reference models and workers and own replica/inference records. Marketplace requests link requester/provider, worker, model, connection, and optionally deployment. Inference usage references an inference request ([schema](../../apps/control-plane/src/db/schema.ts), [deployment relations](../../apps/control-plane/src/db/schema.ts#L112), [marketplace relations](../../apps/control-plane/src/db/schema.ts#L129), [inference relations](../../apps/control-plane/src/db/schema.ts#L165)).

Indexes cover user lookups for sessions/enrollments/API keys; requester/provider/worker lookups for marketplace; deployment/worker lookups for replicas; deployment+status and user lookups for inference; and unique identifiers where required. Sensitive index/field specifics are not enumerated here.

## Migrations and Limitations

There are 14 sequential SQL migrations with Drizzle snapshots and journal ([journal](../../apps/control-plane/drizzle/meta/_journal.json#L1)). See [migration history](migrations.md). No jobs, resource-usage, or credit-ledger table exists. Related: [infrastructure](../infrastructure/README.md), [implementation status](../overview/implementation-status.md).

Verification: schema and migration inventory inspected at source baseline; no live database was queried during documentation work.