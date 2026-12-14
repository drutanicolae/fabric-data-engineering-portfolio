# Architecture

The project uses Microsoft Fabric Lakehouse, PySpark, Delta Lake and Fabric Data Pipelines. The source is Socrata dataset `erm2-nwe9`.

```mermaid
flowchart TD
    API[NYC Open Data API] --> B[Historical backfill]
    API --> L[Late arrivals]
    API --> U[Updated records]
    B --> BR[Bronze JSONL]
    L --> BR
    BR --> S[Silver Delta]
    U --> S
    S --> DQ[Silver quality profiling]
    S --> G[Gold star schema]
    S --> CDF[Delta Change Data Feed]
    CDF --> G
    G --> V[Final validation]
```

## Ingestion and recovery

Backfill uses monthly `created_date` partitions and 10,000-row pages ordered by `created_date, unique_key`. JSONL batches, monthly checkpoints and a central manifest support restart and recovery.

Late arrivals use a seven-day overlap on `:created_at`, persistent staging, keyset pagination and anti-joins against existing Bronze keys. New records are written to their original business month without overwriting existing batches.

The optimized Updated Records notebook uses bounded `:updated_at` extraction with a seven-day overlap and 1,000-row pages. It compares current business values, applies new and changed records to Silver via Delta MERGE, validates affected keys and advances its watermark after success. Staging supports recovery; this is a current-state model, not a complete historical change archive.

## Lakehouse

- `Files/bronze/311_service_requests/year=YYYY/month=MM/`: original batches and late arrivals.
- `Files/metadata/`: ingestion manifest, checkpoints, late-arrival and update watermarks, Gold version watermark.
- `silver_311_service_requests`: typed current state, one row per `unique_key`.
- `gold_fact_service_requests`: one row per request, date keys, dimension keys, duration and status/SLA indicators.
- Gold dimensions: agency, complaint, geography, status, channel and date.

Gold uses deterministic SHA-256 dimension keys. The initial model reads a pinned Silver Delta version. The incremental notebook reads CDF between the last processed and current version, merges dimensions and facts, handles deletes and advances the Gold watermark only after reconciliation. A CDF retention gap requires recovery rather than silently skipping versions. Run with a single writer; individual Delta writes are atomic, not the whole model.

## Validation

At the final recorded Silver/Gold checkpoint (version 22), both contain 23,457,299 unique keys and no null primary keys. Bidirectional key reconciliation found no missing keys. Gold passed 32 structural and 29 applicable business checks; one business check was not applicable.

Silver profiling includes 15 checks. Missing due dates, missing coordinates and temporal anomalies are retained and documented rather than silently discarded. Gold flags invalid dates and uses nullable analytical durations where appropriate. Validation covers the implemented checks, not every possible transformation or source anomaly.

## Operational limitations

- The live API can change during extraction; it exposes current values, not every intermediate edit.
- Bronze's recorded 23,468,827 rows match the actual-count manifest, but the expected count for December is missing. Bronze and Silver snapshots differ by 11,528 rows; same-cutoff key reconciliation has not been demonstrated.
- The checked-in Fabric pipeline JSON is the earlier two-activity export. The final orchestration is documented by screenshots and notebook exports; a current deployable pipeline export is not included.
- The Gold model is the final deliverable. Reporting and semantic models are out of scope.

See [execution evidence](../screenshots/) and [notebook guide](../notebooks/README.md).
