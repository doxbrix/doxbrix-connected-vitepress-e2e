---
title: Handle rate limits
description: Interpret quota headers, smooth bursts, and request higher sustained capacity with evidence.
---

# Handle rate limits

Interpret quota headers, smooth bursts, and request higher sustained capacity with evidence.

## Goal

Keep clients responsive when an organization or endpoint reaches its request budget. Limits use a token bucket per organization, environment, and endpoint class. Short bursts may exceed the documented per-second refill while sustained traffic cannot.

## Procedure

1. Read RateLimit-Limit, Remaining, and Reset headers.
2. Queue optional work before remaining capacity reaches zero.
3. Honor Retry-After exactly after a 429 response.

## Example

```http
RateLimit-Limit: 1200
RateLimit-Remaining: 37
RateLimit-Reset: 4
Retry-After: 4
```

::: warning
Parallel retries from many workers can create a retry storm. Coordinate through a shared limiter or add full jitter.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
