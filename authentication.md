---
title: Authenticate requests
description: Choose service accounts or short-lived user sessions and validate every token safely.
---

# Authenticate requests

Choose service accounts or short-lived user sessions and validate every token safely.

## Goal

Protect an API without distributing long-lived credentials to browsers or mobile clients. Access tokens are JWTs signed by a rotating regional key set. Cache the JWKS response for its max-age and retry once after an unknown key identifier to handle rotations cleanly.

## Procedure

1. Create an OAuth client for the calling application.
2. Exchange authorization codes with PKCE for user sessions.
3. Validate issuer, audience, expiry, and signature on every request.

## Example

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6Im9yYi0yMDI2LTA3In0...
```

::: warning
Never place a service-account secret in frontend code. Use authorization code with PKCE for public clients.
:::

## Operational checklist

| Check | Expected result |
| --- | --- |
| Configuration | Validation completes without warnings |
| Audit trail | The operation records an actor and request ID |
| Recovery | A documented rollback or retry path exists |

## Next steps

Review [Platform overview](./overview.md) for the resource model and [Troubleshoot failed deployments](./troubleshooting.md) before changing production.
