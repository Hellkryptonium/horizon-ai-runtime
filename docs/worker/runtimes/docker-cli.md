# Docker CLI Helper

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Implementation

`DockerCliClient` wraps `execFile` with argument arrays and provides availability, image/network inspection, pull, create/start/stop/remove, inspect, and logs methods ([source](../../../workers/agent/src/runtime/docker.manager.ts#L70)). `buildDockerCreateArgs(options)` returns a fixed Docker argument list including bind publication, memory/CPU caps, read-only filesystem, dropped capabilities, no-new-privileges, internal network, and bounded logs ([function](../../../workers/agent/src/runtime/docker.manager.ts#L37)).

`DockerContainerOptions` contains name, image, memory, CPU, network, and port. `DockerCliClientOptions` allows executable, timeout, and output-buffer overrides. Command errors include a bounded diagnostic string.

## Integration Status and Tests

This client is not instantiated by current worker startup and is not called by `DockerFastApiRuntimeAdapter`; it is a standalone utility. Test coverage verifies argument construction only ([test](../../../workers/agent/src/runtime/docker.manager.test.ts)). Related: [Docker FastAPI adapter](docker-fastapi.md), [technical debt](../../project/technical-debt.md).