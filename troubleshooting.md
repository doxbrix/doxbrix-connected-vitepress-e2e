---
title: Troubleshoot failed deployments
description: Diagnose build, readiness, routing, and permission failures using a repeatable decision path.
---

# Troubleshoot failed deployments

Diagnose build, readiness, routing, and permission failures using a repeatable decision path.

## Goal

Find the first failing stage instead of treating every unsuccessful deployment as a build problem. Build failures occur before a release exists. Readiness failures have a release but never receive traffic. Routing failures happen after readiness and include domain or policy diagnostics.

## Procedure

1. Read the terminal deployment reason and stage.
2. Open the bounded logs for that stage and region.
3. Reproduce with the recorded release and rendered manifest.

## Example

```bash
orbit deployments inspect dep_01JB05 --include-events
orbit logs tail --deployment dep_01JB05 --stage readiness
```

::: warning
Do not redeploy repeatedly before preserving logs and event timestamps. A new attempt can obscure the original failure window.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
