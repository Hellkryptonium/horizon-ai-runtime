# Fake Runtime

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope

`FakeRuntimeAdapter` implements the adapter lifecycle with in-memory handles for tests and development; it does not call an external model service ([source](../../../workers/agent/src/runtime/fake.runtime.ts#L1)). The interface methods are `prepare`, `start`, `stop`, `isRunning`, and `infer` ([contract](../../../workers/agent/src/runtime/runtime.types.ts#L20)).

## Tests and Limitations

Tests cover prepare/start/check/stop behavior ([test](../../../workers/agent/src/runtime/fake.runtime.test.ts)). Results are synthetic and are not evidence of model inference quality or performance. Related: [runtime manager](manager.md), [testing](../../testing/README.md).