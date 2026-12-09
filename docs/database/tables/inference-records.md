# Inference Records

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Relationships

`inference_requests` associates a request with deployment and user, status, attempt/timing metadata, and request/result information. `inference_usage` references a request and records estimated prompt/completion tokens and latency ([schema](../../../apps/control-plane/src/db/schema.ts#L165), [usage](../../../apps/control-plane/src/db/schema.ts#L183)).

Indexes support deployment/status and user request queries. The repository exposes latest-100 reads and create/status/usage operations ([repository](../../../apps/control-plane/src/modules/inference/inference.repository.ts#L9)).

## Limitations and Verification

Usage derives from character counts divided by four, not a model tokenizer. No queue recovery, retention job, or job/credit table exists. Schema and operations verified at baseline; see [inference module](../../backend/modules/inference.md).