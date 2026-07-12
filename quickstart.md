---
title: Production quickstart
description: Deploy a health-checked service, attach a domain, and verify the first request.
---

# Production quickstart

Deploy a health-checked service, attach a domain, and verify the first request.

## Goal

Complete a production-shaped deployment from a local repository in less than fifteen minutes. The deploy command uploads a content-addressed bundle. Orbit waits for readiness checks in every selected region before shifting traffic, so a successful command means the release is serving.

## Procedure

1. Install the Orbit CLI and sign in with device authorization.
2. Initialize a service manifest and deploy the current commit.
3. Attach a managed domain and run the generated smoke test.

## Example

```bash
npm install --global @orbit/cli
orbit login
orbit init --runtime node22
orbit deploy --environment staging
```

::: warning
Do not use --no-wait in release automation unless a later job polls the deployment to a terminal state.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
