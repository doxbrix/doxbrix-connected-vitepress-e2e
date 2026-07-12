---
title: Service manifest reference
description: Define build inputs, runtime settings, health checks, resources, and regions in orbit.yaml.
---

# Service manifest reference

Define build inputs, runtime settings, health checks, resources, and regions in orbit.yaml.

## Goal

Keep deployable service configuration reviewable alongside application code. Unknown manifest keys fail validation. This strictness catches misspellings before a build begins and allows old CLI versions to refuse configuration they do not understand.

## Procedure

1. Declare an immutable runtime and build command.
2. Configure readiness and liveness endpoints.
3. Set minimum and maximum replicas for each region.

## Example

```yaml
runtime: node22
build: npm run build
health:
  readiness: /ready
resources:
  cpu: 500m
  memory: 512Mi
```

::: warning
A liveness endpoint must test process health only. Dependency outages belong in readiness checks to avoid restart loops.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
