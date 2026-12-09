# Sentiment Demo

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope

Run the standalone sentiment sample and connect the worker's Docker FastAPI HTTP adapter to it.

## Steps

From the repository root, build the sample image with `docker build -t horizon/ml-sentiment:0.1 ./docker/ml-sentiment`. Run it bound to loopback with `docker run --rm -p 127.0.0.1:8000:8000 horizon/ml-sentiment:0.1`. Set the worker's `DOCKER_FASTAPI_URL` to that local endpoint and include the image identifier in `DOCKER_APPROVED_IMAGES`; variable names and consumers are in [configuration](../infrastructure/configuration.md).

Register a model using runtime `docker-fastapi`, set the runtime model ID to the approved image identifier, and deploy to a connected worker. The adapter waits for `/health` and submits inference to `/predict` ([adapter](../../workers/agent/src/runtime/docker-fastapi.runtime.ts#L38)).

## Limitations and Related

The worker adapter does not invoke Docker or manage this container; the sample must be started separately. The sample is CPU-oriented and no performance results are published. See [sample contract](../ml/sentiment-sample.md), [runtime docs](../worker/runtimes/docker-fastapi.md), [benchmarks](../benchmarks/README.md).