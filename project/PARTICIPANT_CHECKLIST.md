# Start here — participant checklist

## 1. Input setup
The mandatory data is already included. Open the repository ZIP or the individual files linked in the [download guide](../data/DOWNLOAD_GUIDE.md). External sources are fallback only.
Clone the repository or use Code → Download ZIP and extract. Open terminal in folder containing README.md. Use the verified publisher snapshot included in the repository. If missing, use the official fallback in the data guide; no unrelated substitutes.

| Required file | Format | Minimum input count/check |
| --- | --- | --- |
| data/raw/usgs_events.csv | csv | 50 |
| data/samples/event_schema.json | json | 1 |
| data/samples/example_case.json | json | 1 |


Optional Python 3.11+ standard-library helper: `python scripts/check_inputs.py`. No packages required for this input check. It opens inputs, checks required fields/counts and prints SHA-256; never overwrites. Non-coding participants can inspect files manually. A failed input check is a blocker; follow [download guide](../data/DOWNLOAD_GUIDE.md). Complete source manifest, including licence and actual counts. **Alternative interactive route:** [USGS earthquake search](https://earthquake.usgs.gov/earthquakes/search/). Custom dates 2025-01-01 through 2025-01-08 UTC, worldwide, minimum magnitude 2.5; select CSV and save as usgs_events.csv. If insufficient distinct eligible events, use documented extension before split.


## 2. Work sequence
Acquire USGS fixed CSV; sort time/id, deduplicate, freeze at least 50 distinct eligible events; choose 10+ development and 40+ held-out IDs. Render deterministic input text and separate gold JSON. Same prompt/settings and timeout for two actual local models; run identical held-out cases, plus 10 repeated IDs per model. Retain invalid responses and separately report repeats.

## 3. Deliver evidence
[Detailed deliverables](DELIVERABLES.md), [exact output contract](../templates/OUTPUT_CONTRACT.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md). Submit editable work and actual test results, not just screenshots or empty templates. Record errors, never invent results.

## 4. Completion gate
At least 80 primary held-out attempts plus 20 repeat attempts; all failures in denominator. ≥95% schema-valid and ≥90% exact records for proposed pilot; no-pilot is valid if below threshold. Verify 5 raw-to-gold mappings.

[Assessment rubric](ASSESSMENT_RUBRIC.md). Honest below-pilot outcomes may complete the evaluation; unresolved input, mandatory safety and reproducibility failures cannot count as passes.
