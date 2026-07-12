---
title: Configure environments
description: Model development, staging, and production without copying service definitions.
---

# Configure environments

Model development, staging, and production without copying service definitions.

## Goal

Keep the release artifact identical while changing domains, scaling, secrets, and policy by environment. Overlays merge by key and replace arrays. The rendered manifest is hashed into deployment metadata, making it possible to reproduce exactly which configuration served a request.

## Procedure

1. Define shared defaults in orbit.yaml.
2. Add environment overlays for scaling and domains.
3. Review the rendered manifest before deployment.

## Example

```yaml
environments:
  production:
    replicas: 4
    domains: [api.example.com]
    policy: strict
```

::: warning
Environment overlays should contain references to secrets, never plaintext secret values committed to Git.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
