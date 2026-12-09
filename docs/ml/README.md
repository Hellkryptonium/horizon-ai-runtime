# ML

Scope: model/runtime integration and the standalone ML sample present in this repository. No training pipeline or benchmark suite is included.

| Document | Contents |
|---|---|
| [Sentiment sample](sentiment-sample.md) | FastAPI classifier, endpoint contract, Docker build |

The sample uses Transformers `distilbert-base-uncased-finetuned-sst-2-english`, with model ID override by `MODEL_ID` ([app](../../docker/ml-sentiment/app.py#L8)). It is separate from the current Ollama inference path. Related: [worker runtimes](../worker/runtimes/README.md), [benchmarks](../benchmarks/README.md).

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f` (2026-12-09).