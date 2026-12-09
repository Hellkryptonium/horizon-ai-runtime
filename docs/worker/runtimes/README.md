# Worker Runtimes

Scope: adapter contracts and runtime-specific behavior under `workers/agent/src/runtime/`.

| Document | Runtime/source |
|---|---|
| [Runtime manager](manager.md) | Adapter registry, validation, lifecycle, in-memory handles |
| [Ollama](ollama.md) | Local Ollama API adapter and provisioner |
| [Docker FastAPI](docker-fastapi.md) | Existing FastAPI endpoint adapter |
| [Docker CLI helper](docker-cli.md) | Restricted Docker command utility, not wired to adapter |
| [Fake runtime](fake-runtime.md) | In-memory test/demo adapter |

Shared contracts: [runtime.types.ts](../../../workers/agent/src/runtime/runtime.types.ts#L1), [provisioning.types.ts](../../../workers/agent/src/runtime/provisioning.types.ts#L1). Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.