---
title: Roll back a release
description: Restore a known-good release quickly and preserve evidence for the incident review.
---

# Roll back a release

Restore a known-good release quickly and preserve evidence for the incident review.

## Goal

Reverse a harmful deployment without rebuilding code or editing configuration under pressure. Orbit retains release artifacts and rendered manifests for the configured retention period. Rollback changes the active pointer and traffic weights; it does not run the build pipeline.

## Procedure

1. Identify the last healthy release from deployment history.
2. Start an immediate rollback and watch regional convergence.
3. Open an incident annotation linked to both releases.

## Example

```bash
orbit deployments rollback dep_01JB01 --to rel_01J9ZZ --reason "elevated checkout errors"
```

::: warning
A rollback does not revert external database migrations. Use expand-and-contract migrations so both releases can run during recovery.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
