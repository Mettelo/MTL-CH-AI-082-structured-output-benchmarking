# Getting started

## Setup
Python, CSV, JSON, basic descriptive statistics; no model training.

**Recommended tools:** Python 3.11+, pandas (optional), jsonschema, Ollama; Qwen 2.5 1.5B and Llama 3.2 1B or two pinned compatible small local models. About 2–4 GB downloads, 8 GB RAM recommended; CPU acceptable.

Install [Python](https://www.python.org/downloads/) (3.11 recommended). From repository root run `python -m venv .venv`; activate with `.venv\\Scripts\\Activate.ps1` (Windows PowerShell) or `source .venv/bin/activate` (macOS/Linux). Install chosen dependencies in this environment and record actual versions in requirements.txt.
Install [Ollama](https://ollama.com/download). Run `ollama pull qwen2.5:1.5b`, then `ollama run qwen2.5:1.5b "Reply with READY"`. Record `ollama list` and `ollama --version`. CPU is acceptable; allow time and disk storage. For second model use `ollama pull llama3.2:1b`; check [model page](https://ollama.com/library/llama3.2:1b) for terms and size.

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Open the bundled inputs using the [download guide](../data/DOWNLOAD_GUIDE.md). Run `python scripts/check_inputs.py` from the repository root; complete the source manifest.
3. Inspect actual fields: id, time, mag, depth, place, latitude, longitude; benchmark input text and gold output with event_id, utc_time, magnitude, depth_km, place; preserve missing values as JSON null, exclude missing required ID/time.
4. **Checkpoint:** Open example_case.json, then event_schema.json. The fictional example is for format only; actual benchmark must be built from acquired USGS observations.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Download CSV, inspect headers, count nonunique IDs and nulls; deduplicate on event ID with documented rule. Freeze source hash.
2. Use deterministic template to render each raw record as text, then create separate gold JSON with exact values and declared numeric tolerance 0.001; hold out distinct event IDs. Do not include gold JSON in prompt.
3. Use the included schema and the same prompt/settings for two models. Record actual local runtime, model digest, prompt hash and per-case elapsed time; parse raw response strictly before schema validation.
4. Run both models on all held-out records. Calculate JSON parse rate, schema valid rate, field-level exact/tolerance match, full-record exact match and latency; count invalid outputs as failures. Rerun 10 cases to assess repeatability.
5. Recommend one model only if release targets are met; otherwise recommend revision/manual processing. Document sampling and CPU limitations.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
