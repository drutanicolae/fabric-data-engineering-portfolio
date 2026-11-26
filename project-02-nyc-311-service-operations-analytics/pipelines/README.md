# Pipelines

## PL_NYC_311_Incremental_Orchestrator

The Fabric pipeline coordinates the recurring incremental flow:

1. NB_02_Late_Arrivals — detects and persists newly created records that arrived after the original extraction.
2. NB_03_Updated_Records_Silver — detects source updates and applies the current record state to Silver.

The second activity has an On success dependency on the first. The initial backfill notebook is intentionally excluded from recurring execution.

### Activity policy

- Retry: 2 retries.
- Retry interval: 120 seconds.
- Timeout: 30 minutes per notebook activity.

### Schedule

The pipeline is configured in Microsoft Fabric to run **daily at 06:00, Bucharest time**. The schedule is a Fabric workspace setting; it is not represented in the exported pipeline JSON.

Both activities have completed successful sequential end-to-end runs. Continue monitoring the first autonomous scheduled executions, especially the Updated Records & Silver activity, whose latest recorded run took approximately 27 minutes 38 seconds.
