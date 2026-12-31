# Data acquisition

**Recommended — use the verified snapshot already included.** Open [usgs_events.csv](raw/usgs_events.csv), then choose **Download raw file**, or use **Code → Download ZIP** on the repository and extract it. No external download is needed for the mandatory data. From the extracted repository root, run `python scripts/check_inputs.py` (Python 3.11+; no additional packages). 591 distinct USGS events (1–7 January 2025 UTC; minimum magnitude 2.5); 111,554 bytes. Original `query.csv` retained unchanged. The publisher links below remain available as fallback.


**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

USGS event records: fixed January 1–7 2025 UTC, magnitude ≥2.5 (use all matches or deterministic 50–100 sample). Real event observations; text generated mechanically from raw data. No labelled LLM output bundled.

- Publisher fallback: [USGS fixed historical CSV](https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2025-01-08&minmagnitude=2.5&orderby=time-asc) — [alternative](https://earthquake.usgs.gov/fdsnws/event/1/); filename data/raw/usgs_events.csv.

- [event_schema.json](samples/event_schema.json)
- [example_case.json](samples/example_case.json)

**Required fields:** id, time, mag, depth, place, latitude, longitude; benchmark input text and gold output with event_id, utc_time, magnitude, depth_km, place; preserve missing values as JSON null, exclude missing required ID/time.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. The verified snapshot above is bundled; external links are fallback only.
