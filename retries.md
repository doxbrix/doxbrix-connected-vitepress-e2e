---
title: Design reliable retries
description: Retry transient failures without amplifying incidents or duplicating writes.
---

# Design reliable retries

Retry transient failures without amplifying incidents or duplicating writes.

## Goal

Build clients that recover from throttling and short regional interruptions. The SDKs retry safe reads by default. Writes are retried only when an idempotency key is present, because a disconnected client cannot know whether the server committed the first attempt.

## Procedure

1. Retry only documented transient status codes.
2. Use exponential backoff with full jitter.
3. Attach one stable idempotency key to every logical write.

## Example

```javascript
delay = random(0, min(30_000, 250 * 2 ** attempt))
```

::: warning
Do not retry validation or authorization errors. Repeating a permanent failure wastes quota and hides the real defect.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
