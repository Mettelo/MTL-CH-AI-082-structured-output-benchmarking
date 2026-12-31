# Source register

## Verified bundled snapshot
591 distinct USGS events (1–7 January 2025 UTC; minimum magnitude 2.5); 111,554 bytes. Original `query.csv` retained unchanged.

USGS ComCat, fixed historical query. Attribute USGS and the contributing networks recorded in `net`, `locationSource` and `magSource`; US government works are normally public domain, but source-specific rights must be checked before public redistribution.

[usgs_events.csv](raw/usgs_events.csv)



## USGS fixed historical CSV
- [Direct](https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2025-01-08&minmagnitude=2.5&orderby=time-asc)
- [Publisher](https://earthquake.usgs.gov/fdsnws/event/1/)
- Rights and attribution: USGS data policy: US federal works generally public domain; check contributing networks/third-party restrictions before redistribution.


## Local fixture inventory
- [event_schema.json](samples/event_schema.json)
- [example_case.json](samples/example_case.json)

## Technical references (not data)
- [USGS CSV field descriptions](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php)
- [USGS data licensing](https://www.usgs.gov/data-management/data-licensing)
- [Qwen model](https://ollama.com/library/qwen2.5:1.5b)
- [Llama 3.2 model](https://ollama.com/library/llama3.2:1b)
- [JSON Schema guide](https://json-schema.org/learn/getting-started-step-by-step)

Record actual retrieval date, hash, edition, terms, attribution and redistribution decision in [manifest](metadata/SOURCE_MANIFEST.md). Publisher listings/documented API queries are not proof of actual binary download success. Confirm each file opens; preserve original and keep external data local until rights verified.
