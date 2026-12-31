# Download and access guide

**Recommended — use the verified snapshot already included.** Open [usgs_events.csv](raw/usgs_events.csv), then choose **Download raw file**, or use **Code → Download ZIP** on the repository and extract it. No external download is needed for the mandatory data. From the extracted repository root, run `python scripts/check_inputs.py` (Python 3.11+; no additional packages). 591 distinct USGS events (1–7 January 2025 UTC; minimum magnitude 2.5); 111,554 bytes. Original `query.csv` retained unchanged. The publisher links below remain available as fallback.

## Recommended acquisition and readiness

[Latest data-readiness review](READINESS_STATUS.md) — verified checks, row counts and fingerprints.

**Alternative interactive route:** [USGS earthquake search](https://earthquake.usgs.gov/earthquakes/search/). Custom dates 2025-01-01 through 2025-01-08 UTC, worldwide, minimum magnitude 2.5; select CSV and save as usgs_events.csv. If insufficient distinct eligible events, use documented extension before split.

Use the verified publisher snapshot included in the repository. If missing, use the official fallback in the data guide; no unrelated substitutes. Run `python scripts/check_inputs.py` from repository root. The helper validates the supplied snapshot without overwriting. If a canonical file is missing, use the publisher fallback below; `--download` attempts the listed official API endpoints only. See [participant checklist](../project/PARTICIPANT_CHECKLIST.md). When actual source cannot open, stop and use documented publisher alternatives.

## Required inputs
USGS event records: fixed January 1–7 2025 UTC, magnitude ≥2.5 (use all matches or deterministic 50–100 sample). Real event observations; text generated mechanically from raw data. No labelled LLM output bundled.

### Included starter files (no third-party data download needed for these)
- [event_schema.json](samples/event_schema.json)
- [example_case.json](samples/example_case.json)

Click a file → Download raw file or clone/download ZIP of repository. Keep originals read-only; expected results are evaluation oracles, never model inputs. The fictional fixtures are not actual company data.

### USGS fixed historical CSV

[Direct download or API](https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2025-01-08&minmagnitude=2.5&orderby=time-asc) · [Alternative official route](https://earthquake.usgs.gov/fdsnws/event/1/)

Use the official event API documentation and identical start/end time, magnitude and CSV format if direct query fails. If fewer than 50 complete events, extend the end date to January 15, document before splitting; no changing cohort after evaluation.

Save to `data/raw/usgs_events.csv`. Browser text response: save actual file, not a web page. In repository root run:

```sh
curl -L --fail --retry 3 "https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2025-01-08&minmagnitude=2.5&orderby=time-asc" -o "data/raw/usgs_events.csv"
```

On Windows use `curl.exe`. Rights: USGS data policy: US federal works generally public domain; check contributing networks/third-party restrictions before redistribution.


## Where to go and what to do
1. Download and extract the repository ZIP; the canonical inputs are in `data/raw/`. Open those files first. Only if they are missing, use the official publisher fallback above; never download an entire national dataset unnecessarily.
2. Check content: CSV → spreadsheet or Python csv reader; JSON → JSON parser, JSONL → one JSON object per line; SQLite → DB Browser or Python sqlite3, confirm schema. If file contains HTML or login/error screen, retry the alternative publisher route. For GitHub text files select Download raw file.
3. If the direct URL fails use the indicated publisher route with the same release, date, fields and scope; never silently substitute unrelated or differently dated data. Verify byte size, actual extension and first five records (or fixture entries).
4. Record source URL, acquisition date, exact source edition, filename, bytes, SHA-256, rights, observed counts and baseline anomalies in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
5. **First successful checkpoint:** Open example_case.json, then event_schema.json. The fictional example is for format only; actual benchmark must be built from acquired USGS observations.

**Fields to inspect:** id, time, mag, depth, place, latitude, longitude; benchmark input text and gold output with event_id, utc_time, magnitude, depth_km, place; preserve missing values as JSON null, exclude missing required ID/time.

If all official routes fail, stop and report exact source/filename, URL, error, date and attempts to Mettelo. Do not invent data or claim success. See [troubleshooting](../resources/TROUBLESHOOTING.md).

## Snapshot provenance

591 distinct USGS events (1–7 January 2025 UTC; minimum magnitude 2.5); 111,554 bytes. Original `query.csv` retained unchanged.

USGS ComCat, fixed historical query. Attribute USGS and the contributing networks recorded in `net`, `locationSource` and `magSource`; US government works are normally public domain, but source-specific rights must be checked before public redistribution.

## Reuse and attribution
- USGS fixed historical CSV: USGS data policy: US federal works generally public domain; check contributing networks/third-party restrictions before redistribution.
Do not publish full external raw datasets or model weights without verified licence and approval. Keep synthetic data clearly identified. Model/tool licensing is separate from data rights. See [source register](SOURCE_REGISTER.md).
