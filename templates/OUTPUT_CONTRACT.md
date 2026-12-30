# Exact submission output contract

Minimum required output fields and grain. CSV UTF-8 headers, JSONL one JSON object per line; rates 0–1 unless labelled percent; missing values blank/null with reason. These templates are not answers. Populate actual results. Other D1–D4 files in [deliverables](../project/DELIVERABLES.md) remain required.

| Output path | Required keys/columns | Grain |
| --- | --- | --- |
| data/processed/benchmark.jsonl | event_id,split,input_text,gold | ≥50 IDs; separate gold from prompts |
| outputs/raw_responses.jsonl | model,digest,event_id,split,run_id,repeat,raw_response,elapsed_seconds,parse_ok,schema_ok,field_results,exact_match,error | ≥80 primary plus ≥20 repeat records |
| outputs/metrics.csv | model,primary_attempts,parse_rate,schema_rate,field_accuracy,exact_record_rate,median_latency_seconds,timeouts,repeat_matches,repeat_attempts | one row per model; rates 0–1 |


## Review
At least 80 primary held-out attempts plus 20 repeat attempts; all failures in denominator. ≥95% schema-valid and ≥90% exact records for proposed pilot; no-pilot is valid if below threshold. Verify 5 raw-to-gold mappings.

Report scope, data and licence, methodology, measured results, failed checks, limitations and evidence-backed recommendation. Record actual tool version and rerun command. For source-restricted derived files provide reproducible build plus small approved evidence rather than republishing.
