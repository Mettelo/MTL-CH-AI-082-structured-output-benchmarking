# Data dictionary — initial contract

**Grain and source:** USGS event records: fixed January 1–7 2025 UTC, magnitude ≥2.5 (use all matches or deterministic 50–100 sample). Real event observations; text generated mechanically from raw data. No labelled LLM output bundled.

**Expected fields:** id, time, mag, depth, place, latitude, longitude; benchmark input text and gold output with event_id, utc_time, magnitude, depth_km, place; preserve missing values as JSON null, exclude missing required ID/time.

## Field-level reference

id→event_id: distinct string; time→utc_time: RFC3339 UTC; mag→magnitude: number; depth→depth_km: km; place: string/null; source coordinates context only. Use null for missing values, not zero. Numeric tolerance 0.001; compare timestamps after normalization.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
