# Deliverables specification

Create these in your delivery repository (not the master brief).

| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/benchmark.jsonl; config/scope.md | ≥50 unique event IDs, development/held-out flags, source-derived input and separate gold values. |
| D2 | src/; requirements.txt; config/prompt.txt | Reproducible model runner and schema validator; no embedded reference answers in prompt. |
| D3 | outputs/raw_responses.jsonl; outputs/metrics.csv | Two models × ≥40 held-out cases with parse/schema/field results, latency, raw output and repeat run IDs. |
| D4 | reports/recommendation.md | Comparison, errors by field, failure examples and release/no-release decision. |


D1: source/fixture version, rights, retrieval date/hash, observed counts, stakeholder decision and assumptions. D2: executable entry point or editable workbook with refresh/run steps and actual software versions. D3: case IDs, actual and expected results, failures, traceable evidence and reconciliations; retain full denominator. D4: 1–2 page stakeholder recommendation for AI platform engineering manager, measured results, limitations and next actions, demonstration.

## Submission extras
- Delivery README with setup/run instructions and D1–D4 file mapping.
- reports/final_submission.md using [template](../templates/FINAL_SUBMISSION.md).
- reports/test_report.md using [test template](../templates/TEST_RESULTS.md).
- reports/self_assessment.md with rubric evidence links.

Equivalent editable formats acceptable if mapped explicitly. Do not commit external raw data unless rights permit redistribution and Mettelo approves; use source manifest and retrieval instructions.

**Derived-data handover:** data/processed is ignored by default to avoid accidentally publishing source-derived personal or restricted data. For a small approved non-sensitive derived artefact, explicitly add it with `git add -f data/processed/<filename>` only after rights/checks; otherwise provide the manifest, schema, small permitted example and reproducible processing command instead. Do not force-add an entire raw or processed directory.

## Exact submission evidence

Use the [output contract](../templates/OUTPUT_CONTRACT.md) and blank CSV headers. At least 80 primary held-out attempts plus 20 repeat attempts; all failures in denominator. ≥95% schema-valid and ≥90% exact records for proposed pilot; no-pilot is valid if below threshold. Verify 5 raw-to-gold mappings.
