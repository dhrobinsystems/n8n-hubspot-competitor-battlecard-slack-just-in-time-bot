```markdown
# Sample Execution & Sanitized Output Reference

This document illustrates sanitized sandbox executions and rejected-signal responses for `n8n-hubspot-competitor-battlecard-slack-just-in-time-bot` using synthetic identifiers (`zzz_TEST_` prefix and `.invalid` placeholders).

---

## 1. Sample Inbound Webhook Payload (`POST /webhook/competitor-battlecard`)

```json
{
  "deal_id": "zzz_TEST_DEAL_104",
  "deal_name": "zzz_TEST_Northstar Logistics Expansion",
  "next_discovery_call_at": "2026-12-01T15:00:00.000Z",
  "deal_competitors": [
    "RivalCloud"
  ],
  "call_transcript": "Prospect asked how our webhook retry guarantees compare to VeloceData during peak order spikes."