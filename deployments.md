---
title: Deploy safely
description: Promote immutable releases with health gates, approval policy, and gradual traffic shifts.
---

# Deploy safely

Promote immutable releases with health gates, approval policy, and gradual traffic shifts.

## Goal

Move a verified release to production while limiting the impact of a latent defect. Promotion reuses the exact artifact built in staging. During a canary, Orbit compares the candidate against the stable release and pauses automatically when a configured SLO regresses.

## Procedure

1. Deploy the commit to staging and record the release ID.
2. Promote that release with a ten-percent canary.
3. Watch error and latency gates until Orbit completes the shift.

## Example

```bash
orbit releases promote rel_01JAZ9 --to production \
+  --strategy canary --initial 10 --step 20 --interval 5m
```

::: warning
Changing source or dependencies creates a new release. Never rebuild between staging verification and production promotion.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
