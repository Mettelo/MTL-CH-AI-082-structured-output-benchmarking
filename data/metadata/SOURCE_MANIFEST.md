# Source manifest — complete locally before analysis

| Source / fixture | Official URL or local path | Edition / commit | Retrieved UTC | Actual filename | Bytes | SHA-256 | Licence / attribution | Observed rows | Fields and units | Redistribution decision |
|---|---|---|---|---|---:|---|---|---:|---|---|
| | | | | | | | | | | |

- [ ] Every required file opens correctly.
- [ ] At least five source or fixture records inspected.
- [ ] Actual counts, fields, missingness and scope recorded.
- [ ] Rights, attribution, versions and hash recorded.
- [ ] First checkpoint: Open example_case.json, then event_schema.json. The fictional example is for format only; actual benchmark must be built from acquired USGS observations.
- [ ] Any unresolved download blocker reported with exact route and error.

## Mettelo verified baseline (31 December 2026)
591 distinct USGS events (1–7 January 2025 UTC; minimum magnitude 2.5); 111,554 bytes. Original `query.csv` retained unchanged.

USGS ComCat, fixed historical query. Attribute USGS and the contributing networks recorded in `net`, `locationSource` and `magSource`; US government works are normally public domain, but source-specific rights must be checked before public redistribution.

See [readiness report](../READINESS_STATUS.md) for exact SHA-256, byte counts and verification results. Participant should record actual acquisition date and local hash; publisher metadata remains in original archive where supplied.
