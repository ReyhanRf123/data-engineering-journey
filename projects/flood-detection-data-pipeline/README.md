# Real-Time Flood Detection Data Pipeline

## Project Goal

Design a data pipeline that receives structured flood-detection events from a YOLOv11 computer vision component and makes those events reliable and useful for analysis.

## Planned Architecture

1. **Event source:** structured detection output from the computer vision application.
2. **Ingestion:** receive event records through a defined interface (for example, an API or message queue).
3. **Validation:** check required fields, timestamps, types, and invalid or duplicate records.
4. **Storage:** persist normalized event data in PostgreSQL.
5. **Transformation:** prepare analytical tables and metrics.
6. **Orchestration:** schedule and monitor pipeline tasks.
7. **Analytics:** expose aggregated results for a dashboard or reporting layer.

## Example Event Schema (Draft)

| Field | Description |
|---|---|
| event_id | Unique event identifier |
| camera_id | Pseudonymous camera identifier |
| detected_at | Timestamp of the detection |
| class_name | Detected class label |
| confidence | Model confidence score |
| location_code | Non-sensitive location reference |

The schema is a starting point and will be revised to match the actual model output and project requirements.

## Quality and Privacy Considerations

- Validate required fields and data types.
- Handle duplicate events and late-arriving data.
- Keep timestamps consistent (prefer UTC in storage).
- Do not commit credentials, private CCTV footage, or personally identifying information.
- Distinguish detection of visible flooding from prediction of future flooding.

## Progress

**Status:** Planning
