# Acceptance criteria

| ID | Acceptance evidence |
| --- | --- |
| AC1 | Two actual model runs on ≥40 disjoint held-out cases each; full denominator includes invalid/timeout responses. |
| AC2 | Gold record generation is deterministic and reconciled to five raw source rows; no held-out examples in prompt tuning. |
| AC3 | Report parse and schema validity, per-field accuracy, exact-record rate and median latency; rerun 10 cases. |
| AC4 | Illustrative pilot bar: ≥95% valid JSON/schema and ≥90% exact records; if neither meets bar, explicitly no pilot; a low-scoring honest benchmark still completes challenge. |


## Metric contract
schema validity = valid schema responses / all attempts; field accuracy = correct fields / required fields across all attempts; full-record exact = records with all fields correct / attempts; median latency in seconds.

## Procedure
1. Freeze scope and expected results before scoring. Do not feed reference answers to model/validator.
2. Execute every required case, record failure/time-out and keep full denominator.
3. Independently inspect at least five applicable source/fixture checks. For a workbook trace evidence to original input.
4. Save actual vs expected, pass/fail, evidence path and reason using [test template](../templates/TEST_RESULTS.md).
5. Clean rerun representative cases; report actual command, date and outcome. No fabricated pass.

A below-threshold model can be an honest completed evaluation; do not recommend release if target fails. Mandatory safety/source/reproducibility failures are incomplete until resolved.

## Participant completion gate

At least 80 primary held-out attempts plus 20 repeat attempts; all failures in denominator. ≥95% schema-valid and ≥90% exact records for proposed pilot; no-pilot is valid if below threshold. Verify 5 raw-to-gold mappings.

Validate the [output contract](../templates/OUTPUT_CONTRACT.md). Pilot targets are decision rules, not achieved results. Retain full failure denominators.
