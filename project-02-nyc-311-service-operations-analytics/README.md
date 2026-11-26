# Project 02: NYC 311 Service Operations Analytics

## Objective

Build an end-to-end Microsoft Fabric data platform for NYC 311 service requests, using the NYC Open Data REST API. The project demonstrates API ingestion, resilient incremental processing, Lakehouse architecture, data quality, and analytical reporting.

## Architecture

    NYC Open Data REST API
             |
             v
    Bronze: monthly JSONL batches
             |
             +--> Late Arrivals Engine (:created_at)
             |
             +--> Updated Records Engine (:updated_at)
                         |
                         v
                  Silver Delta table
                  (MERGE by unique_key)
                         |
                   Gold / Power BI
                    (next phase)

The three production notebooks are in [notebooks](./notebooks/). The Fabric pipeline export is in [pipelines](./pipelines/).

## Current status — 2026-11-26

### Completed

- Initial historical extraction and monthly Bronze organization.
- API pagination using a composite keyset cursor (created_date, unique_key) and 10,000-row batches.
- Checkpoints, ingestion manifest, retry handling, batch validation, and recovery logic.
- Late Arrivals Engine using Socrata :created_at, a dedicated watermark, and a seven-day overlap.
- Updated Records Engine using :updated_at, Bronze matching by unique_key, null-safe business-field comparison, and update snapshots.
- Silver processing with Delta MERGE to maintain the current record state by unique_key.
- Fabric pipeline orchestration: NB_02_Late_Arrivals runs first; NB_03_Updated_Records_Silver runs only after success.
- Pipeline retry policy: 2 retries, 120-second interval, 30-minute activity timeout.
- Pipeline schedule configured to run daily at 06:00, Bucharest time.

### Validation

- Silver table: **23,247,787 records** at the latest recorded validation.
- Pipeline activities completed successfully in sequential end-to-end runs.
- A subsequent run on 2026-11-25 completed both activities successfully:
  - Late Arrivals: 10m 38s.
  - Updated Records & Silver: 27m 38s.
- Successful runs confirm the orchestration path. The first autonomous scheduled run should still be monitored.

### Next steps

1. Review and document the final notebook logic and operational metadata.
2. Continue Silver data-quality validation.
3. Design and implement Gold analytical tables.
4. Build the semantic model and Power BI report.
5. Add operational monitoring and failure alerting.

## Difference from Project 01

| Project 01: NYC Taxi | Project 02: NYC 311 |
|---|---|
| Source-provided monthly Parquet files | REST API ingestion implemented from scratch |
| Bulk file download and Spark processing | Monthly partitions and API batches |
| File manifest and incremental downloads | Keyset pagination, checkpoints, and watermarks |
| File-based recovery | Late-arrival recovery and updated-record detection |

## Source

- [NYC 311 Service Requests dataset](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9)
- [Socrata API endpoint](https://data.cityofnewyork.us/resource/erm2-nwe9.json)
