---
"@x402/stellar": patch
---

Accept smart-account payers in facilitator event validation by skipping
non-transfer auth events (e.g. `__check_auth` verifier/policy calls) and
diagnostic events from failed subcalls, while still rejecting transfer-topic
events from any contract other than the expected asset.
