# Fabric pipeline

The recurring workflow processes late arrivals, updates Silver and refreshes Gold incrementally. See the [final pipeline layout](../screenshots/incremental_orchestrator_pipeline.png) and [successful run](../screenshots/incremental_orchestrator_success.png).

The JSON and companion manifest in this folder are the November 24 export of the original two-activity pipeline (Late Arrivals → Updated Records/Silver). They are retained as historical artifacts, not the current deployable definition. The final Gold activity and latest runtime settings are not included in this export.

The original pipeline used two retries, a 120-second retry interval and a 30-minute activity timeout. A daily 06:00 Bucharest schedule was recorded on November 26; current schedule settings have not been independently checked.
