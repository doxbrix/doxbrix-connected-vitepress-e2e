---
title: Control team access
description: Combine organization roles, project grants, service accounts, and approval rules.
---

# Control team access

Combine organization roles, project grants, service accounts, and approval rules.

## Goal

Let developers deploy to staging while requiring an independent production approval. Permissions are additive, while explicit environment restrictions narrow where a principal can act. Audit events record the effective policy and approval chain for each mutation.

## Procedure

1. Assign the Developer role at the project level.
2. Grant the Release Manager role to the on-call group.
3. Require one non-author approval for production promotions.

## Example

```yaml
production:
  promote:
    roles: [release_manager]
    approvals: 1
    disallow_author: true
```

::: warning
Avoid permanent organization-owner access for automation. Service accounts should receive project-level scopes and an expiry date.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
