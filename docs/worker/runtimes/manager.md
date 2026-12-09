# Runtime Manager

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source

`RuntimeManager` validates runtime requests, chooses adapters, runs prepare/start, stores handles and requests, and dispatches stop/inference ([manager](../../../workers/agent/src/runtime/runtime.manager.ts#L13)). `RuntimeRegistry` normalizes names, prevents duplicate registration, and exposes adapters/provisioners ([registry](../../../workers/agent/src/runtime/runtime.registry.ts#L5)).

## Contracts and Side Effects

| Method | Signature intent | Result/side effect |
|---|---|---|
| `listRuntimes()` | no args | Sorted runtime names |
| `checkRuntime(runtime)` | name → `Promise<boolean>` | Calls optional adapter health |
| `provision(runtime, operation, modelId?)` | runtime operation | Dispatches provisioner health/install/list/pull |
| `startDeployment(request)` | validated `RuntimeDeploymentRequest` → `Promise<RuntimeHandle>` | Calls prepare then start; duplicate deployment returns existing handle |
| `stopDeployment(id)` | deployment ID → `Promise<void>` | Stops adapter then removes maps |
| `inferDeployment(id,prompt)` | ID + prompt → `Promise<string>` | Requires known running handle then calls adapter |
| `isDeploymentRunning(id)` | ID → `Promise<boolean>` | Delegates adapter health |

Request validation checks nonempty identity/runtime strings, positive size/RAM, nonnegative optional VRAM, boolean GPU requirement, and positive optional context length ([validation](../../../workers/agent/src/runtime/runtime.manager.ts#L94)). State is held in in-memory maps; process restart loses registrations.

## Dependencies, Errors, Tests

Depends on `RuntimeAdapter`, `RuntimeRegistry`, and provisioner interfaces. Throws `UnsupportedRuntimeError`, `InvalidRuntimeDeploymentError`, and `DeploymentRuntimeNotFoundError`. Tests: [runtime manager](../../../workers/agent/src/runtime/runtime.manager.test.ts), [handler](../../../workers/agent/src/deployment/handler.test.ts). No external database.