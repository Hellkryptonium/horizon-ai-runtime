# Deployment Topology

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Current Topology

| Component | Evidence-based topology |
|---|---|
| Web | Separate Next.js app; browser calls control plane directly |
| Control plane | Single Node/Express server; creates HTTP server and attaches worker WebSocket handling |
| Database | Neon PostgreSQL through serverless HTTP driver |
| Worker | Separate Node process on provider machine; HTTP plus WebSocket to control plane |
| Ollama | Local service reached from worker |
| Docker FastAPI sample | Separate service/container started manually; worker adapter uses HTTP endpoint |

Sources: [control-plane server](../../apps/control-plane/src/server.ts#L11), [web client](../../apps/web/lib/api/client.ts#L1), [worker startup](../../workers/agent/src/index.ts#L35), [database client](../../apps/control-plane/src/db/client.ts#L1).

## Tracked Configuration and Gaps

Tracked configs include per-package manifests/lockfiles, TypeScript configs, Next config, Drizzle config/migrations, and one sentiment Dockerfile. No compose file, app container, hosting provider config, workflow, reverse-proxy config, backup policy, or release automation was found. The `.neon` file is a selector; account/project values are deliberately not reproduced.

Assumptions such as TLS termination, process supervision, firewall policy, database backup, and production scaling are operator decisions not captured by the repository. See [configuration](configuration.md), [system design](../architecture/system-design.md), [technical debt](../project/technical-debt.md).