# Models Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source Structure

Owns model catalog metadata validation and persistence.

| File under `apps/control-plane/src/modules/models/` | Responsibility |
|---|---|
| `models.routes.ts` | Router factory and route registration |
| `models.controller.ts` | Input validation, responses, error mapping |
| `models.service.ts` | Create/read/update/delete use cases |
| `models.repository.ts` | Drizzle model queries |
| `models.validation.ts` | Zod creation/update schema |
| `models.types.ts` | Model and insert types |
| `models.routes.test.ts`, `models.service.test.ts` | HTTP and service validation tests |

## API and Functions

Routes: `POST/GET /api/models`, `GET/PATCH/DELETE /api/models/:modelId` ([routes](../../../apps/control-plane/src/modules/models/models.routes.ts#L7)). Fields include name/version/format/runtime, runtime model ID, size/RAM/VRAM, GPU requirement, architecture, context length, and optional URL; Docker image names receive additional format validation ([schema](../../../apps/control-plane/src/modules/models/models.validation.ts#L3)). Update currently reuses the full model schema.

Service operations `createModel`, `listModels`, `getModel`, `validateModel`, `updateModel`, and `deleteModel` wrap repository methods ([service](../../../apps/control-plane/src/modules/models/models.service.ts#L24)). Delete checks for any referencing deployment and raises `ModelInUseError`. Repository functions create/list/get/update/delete; list orders newest first ([repository](../../../apps/control-plane/src/modules/models/models.repository.ts#L7)).

| Signature | Return | Side effect |
|---|---|---|
| `createModel(input: ModelCreation): Promise<Model>` | Created model | Inserts metadata and normalizes optional values to null |
| `listModels(): Promise<Model[]>` | Newest-first model list | Database read |
| `getModel(modelId: string): Promise<Model>` | Model | Throws `ModelNotFoundError` when absent |
| `validateModel(input: unknown): ModelCreation` | Parsed model input | Zod parse; throws on invalid input |
| `updateModel(modelId: string, input: ModelCreation): Promise<Model>` | Updated model | Full metadata replacement; throws if missing |
| `deleteModel(modelId: string): Promise<void>` | No value | Checks references then deletes; throws not-found/in-use |

## Dependencies, Errors, Tests

Uses shared Express, Zod, Drizzle and optional deployment repository check. There are no external service calls. Domain errors: model not found and model in use; controller maps malformed input to 400, missing model to 404, active reference to 409.

Tests: [routes](../../../apps/control-plane/src/modules/models/models.routes.test.ts), [service](../../../apps/control-plane/src/modules/models/models.service.test.ts). Limitations include full-body update semantics and delete behavior tied to historical deployment rows. See [database](../../database/README.md), [API](../../api/README.md), [status](../../overview/implementation-status.md).