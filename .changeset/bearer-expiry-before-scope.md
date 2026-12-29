---
'@modelcontextprotocol/server': patch
---

`verifyBearerToken` and `requireBearerAuth` now check a token's expiration before `requiredScopes`. A token that is expired, or has no expiration time, and also lacks a required scope is answered `401 invalid_token` instead of `403 insufficient_scope`, so clients refresh it rather than start step-up authorization.
