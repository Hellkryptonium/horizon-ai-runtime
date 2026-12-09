# Hardware Discovery

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source

`workers/agent/src/hardware/detect.ts` contains hardware interfaces, OS/architecture normalization, RAM/GPU probes, and static/dynamic snapshots; `detect.test.ts` tests normalization and resource output.

## Functions and Algorithms

| Function | Inputs → result | Behavior |
|---|---|---|
| `normalizeOperatingSystem(platform)` | platform string → normalized string | Maps `darwin`, `win32`, `linux` to product labels |
| `normalizeArchitecture(architecture)` | architecture string → normalized string | Maps Node `x32` to `ia32`, preserves other values |
| `detectAvailableRamMb()` | no args → `Promise<number>` | macOS tries `memory_pressure -Q`, falls back to `os.freemem`; other OSes use Node free RAM |
| `detectGpu()` | no args → `Promise<{gpu,vramMb}>` | Windows uses PowerShell CIM; other OSes return null fields |
| `detectHardware()` | no args → `Promise<HardwareInfo>` | Combines hostname, CPU count, total/available RAM, GPU, OS, architecture |
| `detectDynamicResources()` | no args → `Promise<DynamicHardwareInfo>` | Rechecks heartbeat resource fields |

Source references: [detector](../../workers/agent/src/hardware/detect.ts#L29), [RAM](../../workers/agent/src/hardware/detect.ts#L53), [GPU](../../workers/agent/src/hardware/detect.ts#L67), [snapshot](../../workers/agent/src/hardware/detect.ts#L103).

## Dependencies, Tests, Limitations

Uses Node `os`, `child_process.execFile`, and `util.promisify`; no package-specific external dependency. Failures in platform probes fall back to null GPU or portable RAM. Complexity is constant work except process calls/JSON parsing. GPU results are platform-limited; free-memory semantics are OS-specific. Tests: [hardware tests](../../workers/agent/src/hardware/detect.test.ts). Related: [worker lifecycle](lifecycle.md), [scheduler](../backend/modules/scheduler.md).