---
title: Run database migrations
description: Coordinate schema changes with rolling releases and make rollback remain possible.
---

# Run database migrations

Coordinate schema changes with rolling releases and make rollback remain possible.

## Goal

Ship a backward-compatible schema change across two application releases. Orbit release hooks can run a migration job once before traffic shifting. The hook must be idempotent because an operator may retry a timed-out deployment.

## Procedure

1. Expand the schema with nullable or dual-written fields.
2. Deploy code that reads both old and new shapes.
3. Backfill, switch reads, and contract only after the rollback window.

## Example

```yaml
hooks:
  preTraffic:
    command: npm run migrate
    timeout: 10m
    idempotency: deployment
```

::: warning
Destructive migrations in a pre-traffic hook can break the still-active release. Contract schemas in a later deployment.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
