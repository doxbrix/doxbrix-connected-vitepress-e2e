---
title: Use the Orbit CLI
description: Automate routine project, deployment, and diagnostic workflows from a terminal or CI job.
---

# Use the Orbit CLI

Automate routine project, deployment, and diagnostic workflows from a terminal or CI job.

## Goal

Run predictable, non-interactive Orbit operations in local shells and build pipelines. Every mutating command supports an idempotency key. Reusing the same key after a network timeout returns the first operation instead of creating a duplicate deployment.

## Procedure

1. Pin the CLI major version in CI.
2. Use --output json for machine-readable responses.
3. Pass --yes only after validating the plan in an earlier step.

## Example

```bash
orbit deploy --environment production --output json \
+  --idempotency-key "$CI_PIPELINE_ID-$CI_COMMIT_SHA"
```

::: warning
Exit code zero means the requested operation reached its documented success state; parse JSON for identifiers, not human console text.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
