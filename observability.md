---
title: Observe production traffic
description: Correlate requests, deployments, logs, metrics, and traces during normal operation and incidents.
---

# Observe production traffic

Correlate requests, deployments, logs, metrics, and traces during normal operation and incidents.

## Goal

Move from an elevated error-rate alert to the responsible release and request traces. Orbit injects request, release, deployment, service, and region attributes into structured logs and OpenTelemetry spans. Exporters batch asynchronously so telemetry outages do not block requests.

## Procedure

1. Start with the service SLO and affected region.
2. Filter traffic by deployment and release ID.
3. Open a representative trace using its request ID.

## Example

```json
{"request_id":"req_01JB04","release_id":"rel_01JAZ9","region":"ap-south-1","duration_ms":83}
```

::: warning
Redaction runs before storage and export. Add custom sensitive field names to the redaction policy before sending production traffic.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
