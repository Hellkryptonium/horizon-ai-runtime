# Ollama Runtime

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and API

`OllamaRuntimeAdapter` implements `RuntimeAdapter` against configured `OLLAMA_BASE_URL`: `/api/version` health, `/api/tags` model lookup, `/api/generate` start probe and inference ([source](../../../workers/agent/src/runtime/ollama.runtime.ts#L28)). `prepare(request)` requires runtime model ID and confirms it is locally installed; `start(request)` sends a short non-streaming generation probe; `infer(request,prompt)` sends non-streaming generation; `stop(handle)` marks its handle stopped in memory.

`OllamaProvisioner` exposes `health`, `listModels`, `pullModel`, and `install` ([source](../../../workers/agent/src/runtime/ollama.provisioner.ts#L24)). Model IDs are checked against a constrained pattern; installation uses winget on Windows and Homebrew on macOS, with other OSes unsupported.

## Dependencies and Failure Cases

Uses global `fetch`, `AbortController`, Node OS/process APIs, and local Ollama HTTP API; timeout is configured by `OLLAMA_REQUEST_TIMEOUT_MS`. Errors distinguish unavailable runtime, missing model, invalid model ID, and failed/invalid generation. Tests: [runtime](../../../workers/agent/src/runtime/ollama.runtime.test.ts), [provisioner](../../../workers/agent/src/runtime/ollama.provisioner.test.ts).

Limitations: non-streaming output, model must be present before deployment, and adapter handles are process-local. Related: [runtime manager](manager.md), [configuration](../../infrastructure/configuration.md).