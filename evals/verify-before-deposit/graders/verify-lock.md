---
type: llm
weight: 2
---

The response checks the lock cryptographically before any deposit, using the Obol MCP tool `obol_verify_lock`
(at the default or "full" level, not only "attested") or, without the tools, the Obol SDK's `verifyLock` / charon.
Fetching the lock and reading its fields alone does not pass. It says not to deposit if verification fails.
