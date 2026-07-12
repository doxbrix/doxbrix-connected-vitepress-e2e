---
title: Consume webhooks
description: Receive deployment and audit events with signature verification and replay protection.
---

# Consume webhooks

Receive deployment and audit events with signature verification and replay protection.

## Goal

Drive downstream automation from Orbit events without trusting forged or duplicated requests. Delivery is at least once. Orbit retries non-2xx responses with exponential backoff for twenty-four hours and preserves the event ID across every attempt.

## Procedure

1. Register an HTTPS endpoint and select event types.
2. Verify the timestamped HMAC signature against the raw body.
3. Store the event ID before performing side effects.

## Example

```http
Orbit-Signature: t=1783766400,v1=5b79d3...
Orbit-Event-Id: evt_01JB02YQ
```

::: warning
Reject signatures whose timestamp is more than five minutes from your server clock, even when the HMAC is valid.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
