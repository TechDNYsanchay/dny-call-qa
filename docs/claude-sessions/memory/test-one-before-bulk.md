---
name: test-one-before-bulk
description: User wants one-item trial runs before any batch that uses external services or credits
metadata:
  node_type: memory
  type: feedback
  originSessionId: 58a747c6-59b0-4a98-8ca3-474d4ba6ecce
  modified: 2026-10-26T06:00:19.831Z
---

Run a single item first, show the result, and only then run the batch. The user stopped a 20-call speech-to-text comparison (2026-10-26) and said "do 1 by one, first test one".

**Why:** the batch spends free credits on paid services, and the user wants to see that one result is right before spending more.

**How to apply:** for anything that calls an external service per item (transcription, scoring, sync backfills, bulk adds), run it on one item, report what came back, and wait for a go-ahead before the rest. Related: [[dny-sales-call-qa-agent]].
