# Requirements

Which small local model, if either, should be used for a controlled structured-output pilot?

## Functional
- FR1: Download CSV, inspect headers, count nonunique IDs and nulls; deduplicate on event ID with documented rule. Freeze source hash.
- FR2: Use deterministic template to render each raw record as text, then create separate gold JSON with exact values and declared numeric tolerance 0.001; hold out distinct event IDs. Do not include gold JSON in prompt.
- FR3: Use the included schema and the same prompt/settings for two models. Record actual local runtime, model digest, prompt hash and per-case elapsed time; parse raw response strictly before schema validation.
- FR4: Run both models on all held-out records. Calculate JSON parse rate, schema valid rate, field-level exact/tolerance match, full-record exact match and latency; count invalid outputs as failures. Rerun 10 cases to assess repeatability.
- FR5: Recommend one model only if release targets are met; otherwise recommend revision/manual processing. Document sampling and CPU limitations.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | Two actual model runs on ≥40 disjoint held-out cases each; full denominator includes invalid/timeout responses. |
| AC2 | Gold record generation is deterministic and reconciled to five raw source rows; no held-out examples in prompt tuning. |
| AC3 | Report parse and schema validity, per-field accuracy, exact-record rate and median latency; rerun 10 cases. |
| AC4 | Illustrative pilot bar: ≥95% valid JSON/schema and ≥90% exact records; if neither meets bar, explicitly no pilot; a low-scoring honest benchmark still completes challenge. |

