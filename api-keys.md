---
title: Manage API keys
description: Issue scoped keys, rotate them without downtime, and investigate unexpected use.
---

# Manage API keys

Issue scoped keys, rotate them without downtime, and investigate unexpected use.

## Goal

Give a server workload the smallest practical set of Orbit permissions. A rotation creates a new key while leaving the previous key active for a configurable overlap window. Key metadata records the creator, last-used time, source network, and applied policy.

## Procedure

1. Create a key with explicit service and environment scopes.
2. Store the secret in a managed secret store.
3. Rotate every ninety days and revoke the predecessor after overlap.

## Example

```bash
orbit keys create ci-deployer --scope deployments:write --environment production
orbit keys rotate key_01JAZ8 --overlap 24h
```

::: warning
Orbit displays the secret once. Losing it requires a rotation; support cannot recover the original value.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
