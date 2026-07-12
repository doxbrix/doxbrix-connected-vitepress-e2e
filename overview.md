---
title: Platform overview
description: Understand how Orbit routes API traffic, separates environments, and records every deployment.
---

# Platform overview

Understand how Orbit routes API traffic, separates environments, and records every deployment.

## Goal

Use Orbit as the control plane between client applications and regional API workloads. A project is the security and billing boundary. Services own deployable releases, while environments attach policy, secrets, and domains without changing the release artifact.

## Procedure

1. Create an organization and a production project.
2. Add a service for each independently deployed API.
3. Promote a tested release from staging to production.

## Example

```bash
orbit projects create payments --region ap-south-1
orbit services create gateway --project payments
```

::: warning
Keep production and staging in separate environments. Reusing one environment makes audit trails and rollback decisions ambiguous.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
