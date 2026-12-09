# Local Development

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Prerequisites

The packages run independently. Install dependencies from each package using its lockfile. Provide local environment values through ignored environment files or the shell; do not commit them.

## Commands

| Package | Install | Development | Build/check/test |
|---|---|---|---|
| Control plane | `npm ci --prefix apps/control-plane` | `npm run dev --prefix apps/control-plane` | `npm run build --prefix apps/control-plane`; `npm test --prefix apps/control-plane`; `npm run db:migrate --prefix apps/control-plane` |
| Web | `npm ci --prefix apps/web` | `npm run dev --prefix apps/web` | `npm run build --prefix apps/web`; `npm run typecheck --prefix apps/web` |
| Worker | `npm ci --prefix workers/agent` | `npm run dev --prefix workers/agent` | `npm run build --prefix workers/agent`; `npm test --prefix workers/agent` |

Control plane requires `DATABASE_URL`; configure `WEB_ORIGINS` and public URL as appropriate. Web reads `NEXT_PUBLIC_CONTROL_PLANE_URL`. Worker needs `CONTROL_PLANE_URL` and enrollment input for first enrollment. See [configuration](configuration.md) for variable names only.

## Sentiment Demo

Build/run the separate sample using the commands in [sample README](../../docker/ml-sentiment/README.md); the worker Docker FastAPI adapter expects a reachable service endpoint and does not launch the container ([adapter](../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L38)).

## Limitations and Related

No root workspace command, Compose stack, CI workflow, or production runbook is committed. Commands above come from package scripts and are not CI-verified. Related: [deployment topology](deployment-topology.md), [guides](../guides/README.md), [testing](../testing/README.md).