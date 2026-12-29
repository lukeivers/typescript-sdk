---
'@modelcontextprotocol/node': patch
---

`toWebRequest`, and so `toNodeHandler`, now accepts an absolute-form HTTP/1.1 request target such as `GET http://localhost:3000/mcp` and uses it as the request URL. Previously the `Host` header was prepended to it, giving an invalid URL and a `500`.
