# Worker Lifecycle

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope

Describe worker startup, enrollment, online operation, reconnect, and shutdown from `workers/agent/src/index.ts`.

## Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Start
  Start --> Detect: detect hardware
  Detect --> Enroll: no reusable worker identity or reenroll requested
  Detect --> Connect: identity available
  Enroll --> PersistIdentity: enrollment response
  PersistIdentity --> Connect
  Connect --> Online: WebSocket opens and hello sent
  Online --> Reconnecting: WebSocket closes
  Reconnecting --> Online: exponential retry succeeds
  Online --> Stopping: SIGINT or SIGTERM
  Stopping --> [*]: stop heartbeat and socket
```

## Startup Functions

`main()` in `src/index.ts` detects hardware, loads identity, optionally calls `registerWorker(config, hardware, token, workerId?)`, constructs runtime registry/manager/handler, starts WebSocket and heartbeat, and optionally starts the terminal REPL ([startup](../../workers/agent/src/index.ts#L35)). Shutdown stops heartbeat and WebSocket on SIGINT/SIGTERM ([shutdown](../../workers/agent/src/index.ts#L89)).

`detectHardware(): Promise<HardwareInfo>` reports hostname, CPU cores, total/available RAM, GPU/VRAM, architecture, and OS ([detector](../../workers/agent/src/hardware/detect.ts#L103)). Dynamic heartbeat detection rechecks available RAM and GPU. macOS available RAM uses `memory_pressure` with Node fallback; GPU discovery currently uses Windows PowerShell only ([hardware](../../workers/agent/src/hardware/detect.ts#L53)).

`createHeartbeatClient(config, detector?, logger?)` returns `sendNow(workerId)`, `start(workerId, sendImmediately?)`, `stop()` ([heartbeat](../../workers/agent/src/heartbeat/heartbeat.ts#L49)). HTTP heartbeat errors are logged and retried on the next timer; a missing worker is surfaced as a distinct error.

## Limitations and Related

The worker does not send an explicit shutdown protocol message or reconcile active runtime handles after restart. See [protocol](protocol.md), [hardware discovery](hardware.md), [runtime docs](runtimes/README.md), and [testing](../testing/README.md).