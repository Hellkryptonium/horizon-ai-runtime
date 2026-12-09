# Docker FastAPI Adapter

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Behavior

`DockerFastApiRuntimeAdapter` implements the runtime interface over a configured HTTP endpoint. `prepare(request)` checks the runtime model ID against the approved-image set and creates a logical handle; `start(request)` polls `/health`; `infer(request,prompt)` POSTs `{ text }` to `/predict` and validates a `{ label, score }` response; stop removes only the logical handle ([source](../../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L22)).

The adapter does not invoke Docker, create a container, or enforce Docker resource arguments. It requires the service to be reachable already. Options include `baseUrl`, `approvedImages`, `timeoutMs`, optional health poll interval, and injectable `fetch` for tests ([options](../../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L9)).

## Dependencies, Errors, Tests

Uses Node `fetch`, URL, AbortController, and runtime error types. Image syntax and allowlist checks reject unsupported identifiers; health timeout and invalid prediction payloads become runtime errors. Tests cover allowlist, health, prediction, timeout, and an already-running endpoint ([tests](../../../workers/agent/src/runtime/docker-fastapi.runtime.test.ts)).

The Docker CLI utility is separate; see [Docker CLI helper](docker-cli.md). The sample model is [sentiment service](../../ml/sentiment-sample.md).