# AI Model Structured Output Benchmarking

**MTL-CH-AI-082 · Mettelo Industry Challenge · AI evaluation / data science · Intermediate · 5–7 days (10–16 hours) · Independent or optional peer review**

## Business problem
An LLM used to map incoming event descriptions to structured records may omit fields, invent values, return malformed JSON or vary between runs.

**Scenario:** A simulated event-data ingestion service. **Decision owner:** AI platform engineering manager. Fictional professional assignment, not a live commission.

## Decision
Which small local model, if either, should be used for a controlled structured-output pilot?

## Scope
Two local models, one schema, at least 50 distinct USGS event records; 10 development and 40 held-out events. Build templated text using factual fields; these are derived benchmark inputs, not real incident narratives. Do not make earthquake predictions.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. 
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data ready to use:** [usgs_events.csv](data/raw/usgs_events.csv). Download the whole repository via **Code → Download ZIP**, extract it, and run `python scripts/check_inputs.py` from the extracted folder. 591 distinct USGS events (1–7 January 2025 UTC; minimum magnitude 2.5); 111,554 bytes. Original `query.csv` retained unchanged. See [data readiness](data/READINESS_STATUS.md) and [download guide](data/DOWNLOAD_GUIDE.md).

**Data:** USGS event records: fixed January 1–7 2025 UTC, magnitude ≥2.5 (use all matches or deterministic 50–100 sample). Real event observations; text generated mechanically from raw data. No labelled LLM output bundled.

- Publisher fallback: [USGS fixed historical CSV](https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2025-01-08&minmagnitude=2.5&orderby=time-asc) — [alternative](https://earthquake.usgs.gov/fdsnws/event/1/); save as `data/raw/usgs_events.csv`.
- [event_schema.json](data/samples/event_schema.json)
- [example_case.json](data/samples/example_case.json)

**Prerequisites:** Python, CSV, JSON, basic descriptive statistics; no model training.

**Tools:** Python 3.11+, pandas (optional), jsonschema, Ollama; Qwen 2.5 1.5B and Llama 3.2 1B or two pinned compatible small local models. About 2–4 GB downloads, 8 GB RAM recommended; CPU acceptable.

**First checkpoint:** Open example_case.json, then event_schema.json. The fictional example is for format only; actual benchmark must be built from acquired USGS observations.

## What to do
1. Download CSV, inspect headers, count nonunique IDs and nulls; deduplicate on event ID with documented rule. Freeze source hash.
2. Use deterministic template to render each raw record as text, then create separate gold JSON with exact values and declared numeric tolerance 0.001; hold out distinct event IDs. Do not include gold JSON in prompt.
3. Use the included schema and the same prompt/settings for two models. Record actual local runtime, model digest, prompt hash and per-case elapsed time; parse raw response strictly before schema validation.
4. Run both models on all held-out records. Calculate JSON parse rate, schema valid rate, field-level exact/tolerance match, full-record exact match and latency; count invalid outputs as failures. Rerun 10 cases to assess repeatability.
5. Recommend one model only if release targets are met; otherwise recommend revision/manual processing. Document sampling and CPU limitations.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/benchmark.jsonl; config/scope.md | ≥50 unique event IDs, development/held-out flags, source-derived input and separate gold values. |
| D2 | src/; requirements.txt; config/prompt.txt | Reproducible model runner and schema validator; no embedded reference answers in prompt. |
| D3 | outputs/raw_responses.jsonl; outputs/metrics.csv | Two models × ≥40 held-out cases with parse/schema/field results, latency, raw output and repeat run IDs. |
| D4 | reports/recommendation.md | Comparison, errors by field, failure examples and release/no-release decision. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | Two actual model runs on ≥40 disjoint held-out cases each; full denominator includes invalid/timeout responses. |
| AC2 | Gold record generation is deterministic and reconciled to five raw source rows; no held-out examples in prompt tuning. |
| AC3 | Report parse and schema validity, per-field accuracy, exact-record rate and median latency; rerun 10 cases. |
| AC4 | Illustrative pilot bar: ≥95% valid JSON/schema and ≥90% exact records; if neither meets bar, explicitly no pilot; a low-scoring honest benchmark still completes challenge. |


**Metrics:** schema validity = valid schema responses / all attempts; field accuracy = correct fields / required fields across all attempts; full-record exact = records with all fields correct / attempts; median latency in seconds.

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: open and inspect bundled data; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [USGS CSV field descriptions](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php)
- [USGS data licensing](https://www.usgs.gov/data-management/data-licensing)
- [Qwen model](https://ollama.com/library/qwen2.5:1.5b)
- [Llama 3.2 model](https://ollama.com/library/llama3.2:1b)
- [JSON Schema guide](https://json-schema.org/learn/getting-started-step-by-step)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
