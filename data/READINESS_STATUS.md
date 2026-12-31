# Data-readiness review — 31 December 2026

**Status: PASS — verified bundled mandatory inputs (3/3).**

591 distinct USGS events (1–7 January 2025 UTC; minimum magnitude 2.5); 111,554 bytes. Original `query.csv` retained unchanged.

**Start:** [usgs_events.csv](raw/usgs_events.csv). Open these files directly or download and extract the repository ZIP, then run `python scripts/check_inputs.py`. No separate publisher download needed. The original publisher-named uploads remain available; use the canonical filenames for project work.

```text
OK data/raw/usgs_events.csv records: 591 bytes: 111554 sha256: e37a0374146ea3a0b696ad7131e82eb7b3e3a4ceb5585c024f7ea83557647c24
OK data/samples/event_schema.json records: 1 bytes: 628 sha256: b9f93cd5454dce41f901f456489f1638c99af4bfc30a00e288b4ff7d83fbd7ea
OK data/samples/example_case.json records: 1 bytes: 375 sha256: b30b38ad4c08e41e4b4085ae68ee3d4215b5e6059a3e1e79f2caf36e11cfcc4d
Input checks: 3 of 3 passed; format/fields/count only.
```

Scope and content checks: 591 distinct USGS events (1–7 January 2025 UTC; minimum magnitude 2.5); 111,554 bytes. Original `query.csv` retained unchanged.

Attribution: USGS ComCat, fixed historical query. Attribute USGS and the contributing networks recorded in `net`, `locationSource` and `magSource`; US government works are normally public domain, but source-specific rights must be checked before public redistribution.

Verified against the uploaded snapshots, not a fresh live publisher request. Input validation is not proof of participant deliverables, model performance, software installation or unrestricted public redistribution. See [download guide](DOWNLOAD_GUIDE.md) for official fallback routes.
