# Account and Identity Tables

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope

Groups `users`, `sessions`, `worker_enrollments`, and `api_keys`, which support account and access workflows. Field-level access-control details are intentionally excluded from public documentation.

## Relationships

Sessions, worker enrollment records, and API-key records are associated with users. User deletion cascades through user-owned dependent records as declared by Drizzle (table definitions are in [schema.ts](../../../apps/control-plane/src/db/schema.ts)). Auth and API-key services consume these records through repositories; see [auth module](../../backend/modules/auth.md) and [API-key module](../../backend/modules/api-keys.md).

## Limitations and Verification

No additional identity providers or account recovery flow were found. Table names and ownership relations were checked against schema/migrations; secret-related columns are not listed.