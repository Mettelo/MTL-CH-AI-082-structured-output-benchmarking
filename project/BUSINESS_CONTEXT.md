# Business context

## Business problem
An LLM used to map incoming event descriptions to structured records may omit fields, invent values, return malformed JSON or vary between runs.

**Scenario:** A simulated event-data ingestion service. **Decision owner:** AI platform engineering manager. Fictional professional assignment, not a live commission.

## Decision
Which small local model, if either, should be used for a controlled structured-output pilot?

## Scope
Two local models, one schema, at least 50 distinct USGS event records; 10 development and 40 held-out events. Build templated text using factual fields; these are derived benchmark inputs, not real incident narratives. Do not make earthquake predictions.

## Current and future state
Current manual or inconsistent processes are a fictional baseline to investigate, not a claim of real company performance. The target is a reproducible bounded workflow with auditable source inputs, controls, measured results and a recommendation the decision owner can inspect. No live client access or real deployment. Record assumptions, stakeholder needs, data rights and limitations; do not overclaim business impact.
