# Frontend Data Layer

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source

| File | Responsibility |
|---|---|
| `apps/web/lib/api/client.ts` | Base URL, `ApiError`, generic request helper |
| `apps/web/lib/api/auth.ts` | Account endpoints |
| `apps/web/lib/api/config.ts` | Control-plane config query |
| `apps/web/lib/api/index.ts` | Worker/model/deployment/marketplace/inference/key API functions |
| `apps/web/lib/query.ts` | React Query hooks and cache invalidation |
| `apps/web/lib/types.ts` | UI domain types |
| `apps/web/stores/deploymentWizardStore.ts` | Multi-step selection state |

## Function Contracts

- `apiRequest<T>(path, init = {}): Promise<T>` uses `fetch`, JSON headers, `credentials: "include"`, and throws `ApiError` for non-2xx responses ([source](../../apps/web/lib/api/client.ts#L8)). Network errors become `CONTROL_PLANE_UNAVAILABLE`.
- `authApi` exposes register/login/current-user/update/delete/logout calls ([source](../../apps/web/lib/api/auth.ts#L4)).
- `ownedWorkersApi`, `apiKeysApi`, `workerProvisioningApi`, `marketplaceApi`, `modelsApi`, `deploymentsApi`, and `inferenceApi` provide typed request wrappers ([source](../../apps/web/lib/api/index.ts#L1)). Mutation helpers serialize JSON bodies; chat completion adds a bearer API key.
- Query hooks such as `useModelsQuery`, `useDeploymentsQuery`, and `useInferenceRequestsQuery` wrap queries; mutations invalidate related cache keys where defined ([source](../../apps/web/lib/query.ts#L7)). Inference request/usage/replica queries poll at configured intervals.
- `useDeploymentWizardStore` exposes step, model, worker, worker-set, and deployment-name state with actions; state is browser-process state ([store](../../apps/web/stores/deploymentWizardStore.ts#L1)).

## Error/Return Semantics and Dependencies

The API client expects JSON responses, uses response status plus an optional structured error, and has a fallback message when parsing fails. `ApiError` carries status/code/message. Uses TanStack Query 5.104.0 and Zustand 5.0.15 ([manifest](../../apps/web/package.json#L11)). No DB interaction occurs in this layer; all data comes from the control plane.

Limitations: no generated OpenAPI types, no web test suite, API response types are partly hand-authored, and error presentation is page-specific. Related: [API](../api/README.md), [frontend](README.md), [testing](../testing/README.md).