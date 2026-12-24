---
"effect": patch
---

Add `maxBatchSize` to the `RpcServer` HTTP protocols, which answers an HTTP request carrying more messages with an empty 413 response before any of them run.
