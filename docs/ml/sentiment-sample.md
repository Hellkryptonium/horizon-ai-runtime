# Sentiment Sample

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Files

| File | Responsibility |
|---|---|
| `docker/ml-sentiment/app.py` | FastAPI app, cached Transformers pipeline, health/metadata/predict routes |
| `docker/ml-sentiment/Dockerfile` | Python image build, dependency install, model warmup, non-root runtime |
| `docker/ml-sentiment/requirements.txt` | Pinned Python package versions |
| `docker/ml-sentiment/README.md` | Manual build/run instructions |

## API and Processing

`GET /health` loads/checks classifier and returns 503 when unavailable; `GET /metadata` returns model/runtime/task; `POST /predict` accepts `{ "text": string }`, 1–4000 characters, and returns label plus score ([app](../../docker/ml-sentiment/app.py#L11)). Prediction uses a cached Transformers sentiment pipeline with CPU device selection and truncation. The classifier is lazily initialized then cached with `lru_cache(maxsize=1)` ([classifier](../../docker/ml-sentiment/app.py#L11)).

## Dependencies, Configuration, Limitations

Python package pins are in [requirements](../../docker/ml-sentiment/requirements.txt#L1). Base image is Python 3.12 slim. `MODEL_ID` is the only application environment variable; its default names the DistilBERT sentiment checkpoint. Build downloads model artifacts; no checksum/pinned model revision was found. The sample exposes port 8000 and uses a non-root UID in its image ([Dockerfile](../../docker/ml-sentiment/Dockerfile#L1)).

No dedicated Python tests or performance measurements are present. Related: [Docker runtime](../worker/runtimes/docker-fastapi.md), [guides](../guides/README.md), [benchmarks](../benchmarks/README.md).