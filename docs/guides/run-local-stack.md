# Run the Local Stack

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope

Start the three independent JavaScript packages for development. This guide does not prescribe production hosting.

## Steps

1. Install dependencies with the per-package `npm ci` commands in [local development](../infrastructure/local-development.md).
2. Configure required control-plane environment variable names from [configuration](../infrastructure/configuration.md), providing values through a local ignored file or shell. Do not place secrets in source control.
3. Start the control plane with `npm run dev --prefix apps/control-plane`; apply migrations with `npm run db:migrate --prefix apps/control-plane` when the target development database needs them.
4. Start the web app with `npm run dev --prefix apps/web` and configure its control-plane URL.
5. In the authenticated UI, create a worker enrollment and provide it to the worker through a local environment or secure shell input. Start the worker with `npm run dev --prefix workers/agent`.
6. Confirm the control-plane health route, worker status, and configured local runtime before creating a deployment.

## Limitations and Related

The worker's `CONTROL_PLANE_URL` example and control-plane `PORT` example have historically differed; configure them consistently rather than relying on examples. Ollama must be reachable and have the selected model available. Docker FastAPI requires a separately running endpoint. See [worker lifecycle](../worker/lifecycle.md), [API](../api/README.md), [sentiment demo](sentiment-demo.md).