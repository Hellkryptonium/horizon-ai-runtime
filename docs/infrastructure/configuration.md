# Configuration

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope

Names and consumers only. No environment values, connection strings, account identifiers, or secrets are reproduced.

## Variables

| Variable | Consumer | Purpose |
|---|---|---|
| `DATABASE_URL` | Control plane and Drizzle config | PostgreSQL connection configuration |
| `PORT` | Control plane server | HTTP listener port |
| `NODE_ENV` | Control plane | Environment-dependent behavior and development-only scripts |
| `WEB_ORIGINS` | Control-plane CORS | Allowed browser origins |
| `PUBLIC_API_URL` | Control plane | Public API base URL returned from config endpoint |
| `NEXT_PUBLIC_CONTROL_PLANE_URL` | Web build/runtime | Browser API base URL |
| `CONTROL_PLANE_URL` | Worker | Control-plane HTTP/WebSocket base URL |
| `WORKER_NAME` | Worker | Optional display name |
| `WORKER_ENROLLMENT_TOKEN` | Worker | Initial/re-enrollment input |
| `HEARTBEAT_INTERVAL_MS` | Worker | Heartbeat cadence |
| `OLLAMA_BASE_URL` | Worker | Local Ollama endpoint |
| `OLLAMA_REQUEST_TIMEOUT_MS` | Worker | Ollama HTTP timeout |
| `OLLAMA_MODEL_ID` | Worker deployment handler | Default local model identifier |
| `DOCKER_REQUEST_TIMEOUT_MS` | Worker | FastAPI adapter timeout |
| `DOCKER_RUNTIME_HOST` | Worker config | Docker helper host setting; not consumed by active adapter |
| `DOCKER_FASTAPI_URL` | Worker | Existing FastAPI endpoint URL |
| `DOCKER_APPROVED_IMAGES` | Worker | Comma-separated image allowlist for adapter validation |
| `MODEL_ID` | Sentiment sample | Optional Transformers checkpoint identifier |

Sources: [control-plane env schema](../../apps/control-plane/src/config/env.ts#L5), [worker config](../../workers/agent/src/config.ts#L5), [web client](../../apps/web/lib/api/client.ts#L1), [sample](../../docker/ml-sentiment/app.py#L8). Example files are `.env.example` in each JS package; values are intentionally not copied here.

## Validation and Limitations

Control-plane environment is Zod-validated at startup. Worker URLs and positive timeout/heartbeat intervals are validated during config load. Web uses a localhost fallback in code. Related: [local development](local-development.md), [backend](../backend/README.md), [worker](../worker/README.md).