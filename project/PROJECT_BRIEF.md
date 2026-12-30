# Project brief

## Business problem
An LLM used to map incoming event descriptions to structured records may omit fields, invent values, return malformed JSON or vary between runs.

**Scenario:** A simulated event-data ingestion service. **Decision owner:** AI platform engineering manager. Fictional professional assignment, not a live commission.

## Decision
Which small local model, if either, should be used for a controlled structured-output pilot?

## Scope
Two local models, one schema, at least 50 distinct USGS event records; 10 development and 40 held-out events. Build templated text using factual fields; these are derived benchmark inputs, not real incident narratives. Do not make earthquake predictions.

**Delivery window:** 5–7 days (10–16 hours)

## Work packages
1. Download CSV, inspect headers, count nonunique IDs and nulls; deduplicate on event ID with documented rule. Freeze source hash.
2. Use deterministic template to render each raw record as text, then create separate gold JSON with exact values and declared numeric tolerance 0.001; hold out distinct event IDs. Do not include gold JSON in prompt.
3. Use the included schema and the same prompt/settings for two models. Record actual local runtime, model digest, prompt hash and per-case elapsed time; parse raw response strictly before schema validation.
4. Run both models on all held-out records. Calculate JSON parse rate, schema valid rate, field-level exact/tolerance match, full-record exact match and latency; count invalid outputs as failures. Rerun 10 cases to assess repeatability.
5. Recommend one model only if release targets are met; otherwise recommend revision/manual processing. Document sampling and CPU limitations.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/benchmark.jsonl; config/scope.md | ≥50 unique event IDs, development/held-out flags, source-derived input and separate gold values. |
| D2 | src/; requirements.txt; config/prompt.txt | Reproducible model runner and schema validator; no embedded reference answers in prompt. |
| D3 | outputs/raw_responses.jsonl; outputs/metrics.csv | Two models × ≥40 held-out cases with parse/schema/field results, latency, raw output and repeat run IDs. |
| D4 | reports/recommendation.md | Comparison, errors by field, failure examples and release/no-release decision. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
