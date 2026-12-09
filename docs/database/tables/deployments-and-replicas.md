# Deployments and Replicas Tables

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Relationships

`deployments` connects a model and worker with optional owner/name and deployment status/timestamps ([schema](../../../apps/control-plane/src/db/schema.ts#L112)). `deployment_replicas` associates additional workers with a deployment and records active-request/concurrency and health timestamps ([schema](../../../apps/control-plane/src/db/schema.ts#L151)). Replica rows cascade with deployment/worker deletion; model/worker references on the main deployment use schema default foreign-key behavior.

The deployment repository creates, lists, looks up, updates status, and deletes deployments ([repository](../../../apps/control-plane/src/modules/deployments/deployments.repository.ts#L6)). Replica repository creates, lists ordered by active count, conditionally claims concurrency, and releases a claim ([repository](../../../apps/control-plane/src/modules/deployments/replica.repository.ts#L8)).

## Limitations and Verification

No unique deployment/worker replica constraint or dedicated replica tests were found. `SCHEDULED` exists in the enum, but the normal create path dispatches directly. Schema and repository behavior inspected at baseline.