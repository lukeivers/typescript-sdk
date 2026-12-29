---
'@modelcontextprotocol/client': patch
---

`createPrivateKeyJwtAuth` and `PrivateKeyJwtProvider` now accept PKCS#8 DER bytes as a `Uint8Array` `privateKey` for asymmetric algorithms such as `ES256`, as documented. Previously signing failed with `"pkcs8" must be PKCS#8 formatted string`.
