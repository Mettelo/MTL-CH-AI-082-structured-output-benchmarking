# Practical implementation walkthrough

This is step-by-step guidance, not completed solution code. Two local models, one schema, at least 50 distinct USGS event records; 10 development and 40 held-out events. Build templated text using factual fields; these are derived benchmark inputs, not real incident narratives. Do not make earthquake predictions.

## Phase 0 — make inputs ready
Open example_case.json, then event_schema.json. The fictional example is for format only; actual benchmark must be built from acquired USGS observations. Complete [source manifest](../data/metadata/SOURCE_MANIFEST.md); record file hashes, field mapping and baseline counts before selecting evaluation examples.

### First practical check: inspect the historical CSV
After downloading, run:

```sh
python -c "import csv; r=csv.DictReader(open('data/raw/usgs_events.csv',encoding='utf-8-sig')); print(r.fieldnames); print(next(r))"
python -m pip install jsonschema
```

Normalize source timestamps to UTC RFC3339 (Z or documented +00:00), preserve missing numeric values as null, and use JSON Schema validation with a format checker (format alone is not enforced by every validator). Create one input string and matching gold record from a real row; compare after parsing. Do not place gold in saved input prompts. Only then run both models with fixed settings and frozen held-out IDs.

## Phase 1 — Prepare

Download CSV, inspect headers, count nonunique IDs and nulls; deduplicate on event ID with documented rule. Freeze source hash.

**Checkpoint:** Open example_case.json, then event_schema.json. The fictional example is for format only; actual benchmark must be built from acquired USGS observations.

## Phase 2 — Design

Use deterministic template to render each raw record as text, then create separate gold JSON with exact values and declared numeric tolerance 0.001; hold out distinct event IDs. Do not include gold JSON in prompt.

**Checkpoint:** Save decisions and working artefact; verify one example independently.

## Phase 3 — Build and execute

Use the included schema and the same prompt/settings for two models. Record actual local runtime, model digest, prompt hash and per-case elapsed time; parse raw response strictly before schema validation.

**Checkpoint:** Record commands, settings and raw evidence before scoring.

## Phase 4 — Validate and compare

Run both models on all held-out records. Calculate JSON parse rate, schema valid rate, field-level exact/tolerance match, full-record exact match and latency; count invalid outputs as failures. Rerun 10 cases to assess repeatability.

**Checkpoint:** Reconcile actual vs expected including failures; retain denominators.

## Phase 5 — Review and hand over

Recommend one model only if release targets are met; otherwise recommend revision/manual processing. Document sampling and CPU limitations.

**Checkpoint:** Link to evidence and write honest stakeholder decision with limitations.


## Metrics
schema validity = valid schema responses / all attempts; field accuracy = correct fields / required fields across all attempts; full-record exact = records with all fields correct / attempts; median latency in seconds.

| ID | Acceptance evidence |
| --- | --- |
| AC1 | Two actual model runs on ≥40 disjoint held-out cases each; full denominator includes invalid/timeout responses. |
| AC2 | Gold record generation is deterministic and reconciled to five raw source rows; no held-out examples in prompt tuning. |
| AC3 | Report parse and schema validity, per-field accuracy, exact-record rate and median latency; rerun 10 cases. |
| AC4 | Illustrative pilot bar: ≥95% valid JSON/schema and ≥90% exact records; if neither meets bar, explicitly no pilot; a low-scoring honest benchmark still completes challenge. |


Save clean rerun instructions. If criterion unmet, report gap rather than claim readiness.
