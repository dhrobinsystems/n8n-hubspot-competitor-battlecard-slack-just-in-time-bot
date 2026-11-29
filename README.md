# n8n-hubspot-competitor-battlecard-slack-just-in-time-bot

**n8n automation workflow that watches HubSpot deal competitor properties and call transcripts for rival mentions, dynamically assembling a tailored objection-handling battlecard and win/loss stats in Slack before the next discovery call.**

```text
+-----------------------+       +----------------------------------------+       +-----------------------+
|  HubSpot Deal / Call  | ----> |  n8n Competitor Battlecard Bot         | ----> |  Slack Deal / Sales   |
|  Transcript Webhook   |       |  1. Auth & Signal Normalization        |       |  Channel Battlecard   |
|  (Competitor Props,   |       |  2. Win/Loss Stats Lookup              |       |  - Win/Loss Record    |
|   Transcript Text)    |       |  3. Rival Detection & Battlecard Build |       |  - Objection & Hook   |
+-----------------------+       +----------------------------------------+       +-----------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Account executives and sales engineers walking into a discovery call often miss subtle competitor cues from deal properties or prior call transcripts—or spend time hunting through static battlecard wikis while a prospect raises a familiar pricing or architecture objection.

| Competitive Enablement Problem | Static Wiki / Manual Prep Failure Mode | Architectural Solution in This Workflow |
| :--- | :--- | :--- |
| **Missed Transcript Mentions** | Reps only check a single competitor field on the deal record even when a prospect mentions a rival on a call. | Evaluates both `deal_competitors` / `competitor_mentions` properties and `call_transcript` / `transcript_excerpt` text with confidence scoring. |
| **Generic Pitching on Discovery Calls** | Reps use one-size-fits-all discovery questions rather than tailoring counter-hooks to the active rival. | Dynamically assembles a competitor-specific battlecard with historical win/loss counts, top objections, and discovery counter-hooks. |
| **No-Secret / Portable Config** | Hardcoding environment-variable lookups (`$env`) or legacy node schemas breaks across n8n Cloud and self-hosted setups. | Centralizes runtime settings in a `Set` node (`Workflow Configuration (Edit Here)`) using modern n8n v1/v2 node versions. |
| **Safe Staging & Dry Runs** | Testing webhook triggers during sales play refinement can flood active Slack deal rooms. | Defaults `sandbox_mode` to `true` and `enable_slack_delivery` to `false`, requiring both `sandbox_mode === false` and `enable_slack_delivery === true` before live Slack dispatch. |
| **Fail-Closed Ingress & Fault Tolerance** | Invalid payloads or transient API/Slack errors halt the webhook without structured diagnostics. | Enforces header secret verification, input validation (`400`/`401` status codes), closed-deal HubSpot search filters, and `onError: continueRegularOutput` on external nodes. |

---

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### Visual Flow Diagram (Mermaid)

```mermaid
flowchart TD
    A["Inbound Deal and Transcript Signal Webhook"] --> B["Workflow Configuration (Edit Here)"]
    B --> C["Normalize Signal and Config"]
    C --> D{"Gate: Valid Signal?"}
    D -- "No (400 / 401)" --> E["Build Rejected Signal Response"]
    E --> F["Respond Rejected Signal"]
    D -- "Yes" --> G{"Gate: SANDBOX_MODE Stats?"}
    G -- "True (Default)" --> H["Load Sandbox Win/Loss Stats"]
    G -- "False (Live)" --> I["Fetch HubSpot Historical Deals"]
    I --> J["Compute Live HubSpot Win/Loss Stats"]
    H --> K["Match Rivals and Assemble Battlecard"]
    J --> K
    K --> L{"Gate: SANDBOX_MODE Slack?"}
    L -- "True or Slack Disabled" --> M["Simulate Slack Battlecard Post (Sandbox)"]
    L -- "False and Slack Enabled" --> N["Post Battlecard to Slack"]
    M --> O["Finalize Battlecard Response"]
    N --> O
    O --> P["Respond Battlecard Decision"]
```

### Stage-by-Stage Node Breakdown

1. **Triggers, Config & Normalization**
   - **`Inbound Deal & Transcript Signal Webhook`**: Listens on `POST /webhook/competitor-battlecard` with `responseMode: responseNode`.
   - **`Workflow Configuration (Edit Here)`**: Holds `sandbox_mode`, `enable_slack_delivery`, `battlecard_shared_secret`, `slack_channel_name`, `min_mention_confidence`, and `tracked_competitors_csv`.
   - **`Normalize Signal & Config`**: Validates `X-Battlecard-Secret` when configured, checks for a deal identifier (`deal_id` or `deal_name`) and at least one competitor or transcript signal, and prepares the tracked competitor list and sandbox win/loss fixtures.
   - **`Gate: Valid Signal?`**: Routes invalid or unauthorized requests to **`Build Rejected Signal Response`** and **`Respond Rejected Signal`** (returning HTTP `401` for `UNAUTHORIZED_BATTLECARD_SECRET` and HTTP `400` for missing/invalid signal fields).

2. **Data Fetching, Extraction, Diffing & Rival Matching**
   - **`Gate: SANDBOX_MODE Stats?`**: Loads deterministic win/loss stats in **`Load Sandbox Win/Loss Stats`** when `sandbox_mode` is `true`, or queries closed HubSpot deals (`dealstage` in `["closedwon", "closedlost"]`) via **`Fetch HubSpot Historical Deals`** (`POST https://api.hubapi.com/crm/v3/objects/deals/search`) and aggregates wins/losses in **`Compute Live HubSpot Win/Loss Stats`** when `false`.
   - **`Match Rivals & Assemble Battlecard`**: Deduplicates candidate rivals case-insensitively (giving canonical casing priority to `tracked_competitors_csv`), scores rival mentions across `deal_property` (`+0.75`) and `call_transcript` (`+0.65`, capped at `1.0`), filters by `min_mention_confidence`, attaches win/loss stats and objection/counter-hook playbooks, and formats `battlecard.slack_text`.

3. **Slack Delivery, Finalization & Response**
   - **`Gate: SANDBOX_MODE Slack?`**: Evaluates an `OR` condition (`sandbox_mode === true` OR `enable_slack_delivery === false`). Routes to **`Simulate Slack Battlecard Post (Sandbox)`** whenever `sandbox_mode` is `true` or `enable_slack_delivery` is `false`, and routes to **`Post Battlecard to Slack`** (`onError: continueRegularOutput`) only when `sandbox_mode` is `false` and `enable_slack_delivery` is `true`.
   - **`Finalize Battlecard Response` & `Respond Battlecard Decision`**: Evaluates live Slack success/failure status (`LIVE_SLACK_DISPATCHED`, `LIVE_SLACK_DISPATCH_FAILED`, `SANDBOX_SIMULATED`, or `LIVE_SLACK_DISABLED_BY_FLAG`) and returns the structured JSON response.

---

## Prerequisites & Required Scopes / Credentials

### Runtime & n8n Requirements
- **n8n Version:** `v1.40.0` or later (self-hosted or n8n Cloud).
- **Pre-Run Checklist:**
  - Keep `sandbox_mode=true` and `enable_slack_delivery=false` during initial testing.
  - Customize `tracked_competitors_csv` and `sandbox_win_loss_stats` to match your competitive landscape.
  - Configure `battlecard_shared_secret` if your HubSpot workflow or call-recording integration sends `X-Battlecard-Secret`.

### HubSpot & Slack Credentials
- **HubSpot Credential (Live Mode):** Private App or OAuth token (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`) with `crm.objects.deals.read`.
- **Slack Credential (Live Mode):** Slack Bot token (`YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID`) with `chat:write` in `YOUR_SLACK_CHANNEL_NAME`.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Import Workflow
1. In n8n, open **Workflows → Import from File** and select `workflow.json`.
2. Leave `sandbox_mode` as `true` and `enable_slack_delivery` as `false` in **Workflow Configuration (Edit Here)**.
3. Save and activate the workflow (or use the Test webhook URL while editing).

### Step 2: Run a Sandbox Battlecard Test
Send a synthetic payload using `zzz_TEST_` identifiers and `.invalid` placeholders:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/competitor-battlecard" \
  -H "Content-Type: application/json" \
  -d '{
    "deal_id": "zzz_TEST_DEAL_104",
    "deal_name": "zzz_TEST_Northstar Logistics Expansion",
    "next_discovery_call_at": "2026-12-01T15:00:00.000Z",
    "deal_competitors": ["RivalCloud"],
    "call_transcript": "Prospect asked how our webhook retry guarantees compare to VeloceData during peak order spikes."
  }'
```

Confirm both `RivalCloud` (from `deal_property`) and `VeloceData` (from `call_transcript`) appear in `matched_competitors` and `slack_delivery.status` equals `"SANDBOX_SIMULATED"`.

### Step 3: Controlled Live Cutover
1. Bind your HubSpot and Slack credentials in **Fetch HubSpot Historical Deals** and **Post Battlecard to Slack**, and set `slack_channel_name` to your target channel.
2. Set `sandbox_mode=false` and `enable_slack_delivery=true` in **Workflow Configuration (Edit Here)**.
3. Test with a synthetic `zzz_TEST_` deal first, verify the Slack battlecard formatting, and then connect your live HubSpot or call-transcript webhook.

---

## Configuration / Environment Variables & Parameters

| Parameter | Type | Default | Required | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `sandbox_mode` | Boolean | `true` | Yes | Uses sandbox win/loss fixtures and simulates Slack delivery when `true`. |
| `enable_slack_delivery` | Boolean | `false` | No | Enables live Slack posting only when `sandbox_mode` is `false` and `enable_slack_delivery` is `true` (`OR` gate routes to simulation otherwise). |
| `battlecard_shared_secret` | String | `""` | Recommended | When non-empty, requires matching `X-Battlecard-Secret` header (`401` on mismatch). |
| `slack_channel_name` | String | `YOUR_SLACK_CHANNEL_NAME` | Conditional | Target Slack channel name for live battlecard posts. |
| `min_mention_confidence` | Number | `0.6` | No | Minimum confidence score (`0.0` to `1.0`) required to include a rival in the battlecard. |
| `tracked_competitors_csv` | String | `RivalCloud,PeakCRM,VeloceData,NimbusSuite` | Yes | Comma-separated competitor names watched across properties and transcripts. |

---

## Data / Payload / Field / Assertion Reference

### Rival Confidence Scoring Rules

| Signal Source | Score Contribution | Max Score | Notes |
| :--- | :--- | :--- | :--- |
| `deal_property` (`deal_competitors` / `competitor_mentions`) | `+0.75` | `1.0` | Matches normalized competitor names from deal properties. |
| `call_transcript` (`call_transcript` / `transcript_excerpt` / `notes`) | `+0.65` | `1.0` | Case-insensitive substring match against call transcript/notes text. |
| Combined (`deal_property` + `call_transcript`) | `1.0` (capped) | `1.0` | High-confidence multi-signal rival mention. |

### Rejected Signal Status Codes

| Error Code | HTTP Status | Trigger Condition |
| :--- | :--- | :--- |
| `UNAUTHORIZED_BATTLECARD_SECRET` | `401` | `battlecard_shared_secret` is configured and `X-Battlecard-Secret` does not match. |
| `MISSING_DEAL_IDENTIFIER` | `400` | Neither `deal_id`/`hs_deal_id` nor `deal_name`/`dealname` is provided. |
| `MISSING_COMPETITOR_AND_TRANSCRIPT_SIGNAL` | `400` | Both deal competitor properties and call transcript/notes text are empty. |

---

## Error Handling, Rate Limits & Edge Cases

- **Authentication & Missing Input Errors (`401` / `400`):** Invalid secrets return `UNAUTHORIZED_BATTLECARD_SECRET` with HTTP status `401`; missing deal identifiers or missing competitor/transcript signals return `400` via **`Respond Rejected Signal`**.
- **Closed-Deal Filtering & HubSpot Failures:** **`Fetch HubSpot Historical Deals`** (`timeout: 15000`) filters to `dealstage` in `["closedwon", "closedlost"]` and uses `onError: continueRegularOutput`; if HubSpot fails, **`Compute Live HubSpot Win/Loss Stats`** marks `win_loss_source: "LIVE_HUBSPOT_LOOKUP_FAILED_EMPTY_STATS"` without aborting the workflow.
- **Slack Delivery & Flag Handling:** **`Gate: SANDBOX_MODE Slack?`** (`OR` gate on `sandbox_mode === true` or `enable_slack_delivery === false`) prevents live Slack posts when either flag blocks dispatch, and **`Post Battlecard to Slack`** uses `onError: continueRegularOutput` so **`Finalize Battlecard Response`** can report `LIVE_SLACK_DISPATCH_FAILED` cleanly.
- **Empty or Unmatched Transcripts:** If no competitor meets `min_mention_confidence`, `matched_competitors` is returned as `[]` and `battlecard.slack_text` states that no tracked competitor mentions met the threshold.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Webhook returns `401` (`UNAUTHORIZED_BATTLECARD_SECRET`) | `battlecard_shared_secret` is set and `X-Battlecard-Secret` header is missing or different. | Pass the matching secret in `X-Battlecard-Secret` or clear `battlecard_shared_secret` for local testing. |
| Webhook returns `400` (`MISSING_DEAL_IDENTIFIER` or `MISSING_COMPETITOR_AND_TRANSCRIPT_SIGNAL`) | Payload omitted deal name/ID or provided neither competitor properties nor transcript/notes text. | Include `deal_id` or `deal_name` along with `deal_competitors` or `call_transcript`. |
| Expected rival is missing from `matched_competitors` | Rival name is not in `tracked_competitors_csv` or its confidence score is below `min_mention_confidence`. | Add the competitor name to `tracked_competitors_csv` or lower `min_mention_confidence` (for example to `0.6`). |
| Slack message does not post when `sandbox_mode` is `false` | `enable_slack_delivery` is still `false` (blocking the `OR` gate) or the Slack credential is not selected. | Set `enable_slack_delivery=true` and bind your Slack credential in **Post Battlecard to Slack**. |
| Live HubSpot history returns zero wins or losses | Only `closedwon` and `closedlost` deals are queried, or competitor names are not in `dealname` / `closed_lost_reason`. | Verify closed deal stage values and competitor mentions in `dealname` or `closed_lost_reason`, or pass structured stats via `sandbox_win_loss_stats`. |

---

## Repository Layout

```text
n8n-hubspot-competitor-battlecard-slack-just-in-time-bot/
├── workflow.json                 # Importable n8n competitor battlecard workflow
├── README.md                     # Full architectural documentation, scoring rules, setup & troubleshooting
├── DISCLAIMER.md                 # Standalone liability limitation & CRM automation risk disclaimer
├── LICENSE                       # MIT License (© 2026 dhRobin Systems)
├── CHANGELOG.md                  # Semantic changelog starting at v1.0.0
├── .env.example                  # Sanitized environment/parameter reference template
├── .gitignore                    # Ignores local secrets, .env files, test artifacts & OS files
└── examples/
    └── sample-output.md          # Sanitized sample inbound signal, battlecard output & 400/401 responses
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-competitor-battlecard-slack-just-in-time-bot`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
