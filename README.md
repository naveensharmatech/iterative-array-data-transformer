<p align="center"><img src="docs/assets/banner.svg" alt="Iterative Array Data Transformer" width="100%"></p>

<h1 align="center">Iterative Array Data Transformer</h1>

<p align="center"><strong>A design for batch record transformation with iterator/aggregator patterns: parse, normalise, and emit consistent structured payloads.</strong></p>

<p align="center">
<img alt="Make" src="https://img.shields.io/badge/Make-Workflow_design-6D28D9?style=flat-square">
<img alt="JSON" src="https://img.shields.io/badge/JSON-Structured_payloads-000000?style=flat-square&logo=json">
</p>

<p align="center">
<a href="https://naveensharma.net/">Naveen Sharma</a> · <a href="https://opility.com/">Opility</a> · <a href="https://www.linkedin.com/in/naveensharmatech/">LinkedIn</a>
</p>

## Overview

Automation platforms often receive data as batches: arrays of records with inconsistent casing, dates in mixed formats, domains buried in URLs, and fields that need renaming before another system can use them. This repository documents a transformation design for that problem, built around the iterator/aggregator pattern used in Make-style workflows.

It is a design study: the repository currently contains this README and supporting repository templates only. It does not include executable transformation code, a Make scenario export, automated tests, or a deployable workflow.

## Proposed design

```mermaid
flowchart LR
  A["Batch records"] --> B["Iterator<br/>one record at a time"]
  B --> C["Parse & normalise<br/>text, dates, domains"]
  C --> D["Validate<br/>required fields"]
  D --> E["Aggregator<br/>structured output"]
  D -.->|invalid record| F["Route to review"]
```

1. **Iterate** — split the incoming array so each record is processed independently; one bad record never blocks the batch.
2. **Parse** — extract structured values from free text with regular expressions (for example, isolating a tracking domain from a URL).
3. **Normalise** — consistent casing, trimmed whitespace, ISO dates, typed numbers, and stable field names.
4. **Validate** — check required fields per record and route failures to review with the original payload attached.
5. **Aggregate** — reassemble the cleaned records into a single structured payload for the next system.

## Illustrative transformation (synthetic example)

```json
{
  "input_record": {
    "Company": "  Example Ltd ",
    "Website": "https://www.example.com/pricing?utm_source=newsletter",
    "SignupDate": "22/12/2026",
    "Seats": "25"
  },
  "output_record": {
    "company": "Example Ltd",
    "domain": "example.com",
    "signup_date": "2026-12-22",
    "seats": 25
  }
}
```

## Design focus

- Batch processing with iterator and aggregator patterns
- Text parsing and regular expressions
- Field mapping and type normalisation
- Per-record validation and failure routing
- Consistent structured payloads for downstream systems

## Related work

- [Customer Inquiry Router](https://github.com/naveensharmatech/customer-inquiry-router-zapier) — classification and routing workflow.
- [CRM Revenue Operations Workflow](https://github.com/naveensharmatech/crm-revenue-operations-workflow) — CRM workflow design.
- [Portfolio](https://naveensharma.net/) — Naveen Sharma, AI Automation & Integration Engineer.
