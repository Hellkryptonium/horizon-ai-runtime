# Marketplace Request Tables

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Relationships

`connection_requests` links requester, provider, and worker with status and expiry/response timestamps. `deployment_requests` adds model, accepted connection, optional resulting deployment, name, status, expiry, and response timestamps ([schema](../../../apps/control-plane/src/db/schema.ts#L68), [schema](../../../apps/control-plane/src/db/schema.ts#L129)).

Indexes support requester/provider/worker and status lookups. The repository lists requests for either party and performs expiry sweeps during service list calls ([repository](../../../apps/control-plane/src/modules/marketplace/marketplace.repository.ts#L46)).

## Limitations and Verification

No dedicated marketplace test file exists. Approval and deployment association span multiple operations. Table relationships/indexes verified against schema and migration 0013.