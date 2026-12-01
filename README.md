# n8n HubSpot Notion SOP Runbook Drift Sync Generator

Automatically audits live HubSpot CRM pipeline stages, watched property enumeration values, and lead-routing automation flows against an internal Notion SOP database, detecting configuration drift and generating or updating runbook pages with deterministic fingerprints and dry-run safety gates.

```text
[Schedule / Webhook Trigger]
           │
           ▼
[Normalize Config & Guardrails] ──(missing/invalid)──▶ [Halt & Emit Error Record]
           │ (valid)
           ▼
[Fetch HubSpot Config Sources] (Deal Pipelines, Ticket Pipelines, Contact Properties, Routing Flows)
           │
           ▼
[Normalize Snapshot & Compute FNV-1a Fingerprints]
           │
           ▼
[Query Notion SOP Database] ──▶ [Detect Config vs Notion Drift]
                                           │
                      ┌────────────────────┴────────────────────┐
                      ▼ (no drift)                              ▼ (drift found)
            [Build Audit Report]                        [DRY_RUN Safety Gate]
                      │                                           │
                      │                           ┌───────────────┴───────────────┐
                      │                           ▼ (DRY_RUN=true)                ▼ (DRY_RUN=false)
                      │                   [Build Audit Report]            [Render SOP Payloads]
                      │                           │                               │
                      │                           │                               ▼
                      │                           │                     [Create / Update Notion SOP]
                      │                           │                               │
                      │                           │                               ▼
                      │                           │                     [Aggregate Outcomes]
                      │                           │                               │
                      └───────────────────────────┴───────────────────────────────┘
                                                          │
                                                          ▼
                                            [Post Drift Summary to Slack]
```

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
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Revenue operations SOPs frequently fall out of sync with live CRM reality when an admin adds a deal stage, edits a lead-status enumeration option, or toggles a lead-routing workflow without updating internal documentation. Manual documentation reviews fail under day-to-day operational load, causing SDRs, AEs, and RevOps engineers to follow stale playbooks.

This workflow treats live HubSpot configuration metadata as the source of truth for schema and routing definitions, normalizes it into canonical records with deterministic fingerprints, compares those fingerprints against existing Notion SOP entries, and enforces strict dry-run and mutation-cap guardrails before modifying Notion pages.

| Design Dimension | Problem in Ad-Hoc Ops Scripts | How This Workflow Solves It |
| --- | --- | --- |
| **Reliability** | Partial API responses or single-endpoint failures abort the entire run or silently drop categories. | Each HubSpot HTTP request uses `onError: continueErrorOutput` and merges cleanly into `Normalize HubSpot Config Snapshot`, which safely defaults missing collections to empty arrays. |
| **Idempotency** | Repeated runs create duplicate Notion SOP pages or re-write unchanged documentation on every schedule tick. | Every tracked object receives a deterministic `sopKey` (`pipeline:<type>:<id>`, `enum:contacts:<name>`, `routing:flow:<id>`) and an FNV-1a 32-bit `fingerprint` over canonicalized JSON. Pages are only created or updated when `sopKey` is new or `fingerprint` changes. |
| **Safety Gates** | Unchecked automation can flood a Notion workspace with dozens of unexpected pages or mutate live records during testing. | `DRY_RUN` defaults to `true`, `SANDBOX_MODE` defaults to `true`, `Validate Config & Safety Flags` blocks runs using placeholder IDs, and `MAX_NOTION_MUTATIONS_PER_RUN` caps mutations per execution. |
| **Observability** | Silent background runs leave RevOps teams unsure whether documentation is current or why a run skipped writes. | `Build Audit & Drift Report` produces a structured JSON report and concise Slack summary containing `runId`, counts, `DRY_RUN` status, and per-item drift actions (`CREATE`, `UPDATE`, `ARCHIVE_CANDIDATE`). |
| **Schema & Data Integrity** | Unsorted stage arrays, hidden picklist options, or test objects (`zzz_TEST_`) cause noisy false-positive drift alerts. | Stages and enumeration options are sorted deterministically by `displayOrder`, hidden options are excluded, and `zzz_TEST_` prefixed items are ignored during normalization. |
| **Failure Modes** | Malformed configuration, transient HTTP 429/5xx responses, or runaway drift batches can cascade into outages. | Pre-run validation halts early on unconfigured database IDs, HTTP nodes configure retries and timeouts, error branches continue without crashing the runner, and drift items are sliced by `MAX_NOTION_MUTATIONS_PER_RUN`. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
+-------------------------------------------------------------------+
| Triggers: Schedule Drift Audit Trigger OR Manual / Webhook Trigger |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| Normalize Runtime Config -> Validate Config & Safety Flags        |
|   [Invalid / Placeholder] ---> Handle Missing Config or Guard Halt  |
+-------------------------------------------------------------------+
                                  | (Valid)
                                  v
+-------------------------------------------------------------------+
| Parallel HubSpot Metadata Fetchers                                |
|  - Fetch HubSpot Deal Pipelines                                   |
|  - Fetch HubSpot Ticket Pipelines                                 |
|  - Fetch HubSpot Contact Properties                               |
|  - Fetch HubSpot Routing Flows                                    |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| Merge HubSpot Snapshot Sources -> Normalize HubSpot Config Snapshot |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| Query Existing Notion SOP Pages -> Detect Config vs Notion Drift    |
+-------------------------------------------------------------------+
                                  |
                                  v
                        [Any Drift Detected?]
                        /                   \
                   (No)                     (Yes)
                     |                        |
                     |                        v
                     |                [DRY_RUN Safety Gate]
                     |                /                 \
                     |          (true)                  (false)
                     |            |                       |
                     |            |                       v
                     |            |            Render SOP Markdown Payloads
                     |            |                       |
                     |            |                       v
                     |            |            Route CREATE vs UPDATE/FLAG
                     |            |               /               \
                     |            |         (CREATE)          (UPDATE/FLAG)
                     |            |             |                   |
                     |            |             v                   v
                     |            |     Create Notion SOP     Update Notion SOP
                     |            |           Page              Page Metadata
                     |            |               \               /
                     |            |                v             v
                     |            |           Aggregate Mutation Outcomes
                     |            |                       |
                     +------------+-----------------------+
                                  |
                                  v
                    Build Audit & Drift Report
                                  |
                                  v
                    Post Drift Summary to Slack
```

### Mermaid Architecture Diagram

```mermaid
flowchart TD
    A["Schedule Drift Audit Trigger"] --> C["Normalize Runtime Config"]
    B["Manual / Webhook Drift Trigger"] --> C
    C --> D["Validate Config & Safety Flags"]
    D -- "Invalid or Placeholder" --> E["Handle Missing Config or Guard Halt"]
    D -- "Valid" --> F1["Fetch HubSpot Deal Pipelines"]
    D -- "Valid" --> F2["Fetch HubSpot Ticket Pipelines"]
    D -- "Valid" --> F3["Fetch HubSpot Contact Properties"]
    D -- "Valid" --> F4["Fetch HubSpot Routing Flows"]
    F1 --> G["Merge HubSpot Snapshot Sources"]
    F2 --> G
    F3 --> G
    F4 --> G
    G --> H["Normalize HubSpot Config Snapshot"]
    H --> I["Query Existing Notion SOP Pages"]
    I --> J["Detect Config vs Notion Drift"]
    J --> K{"Any Drift Detected?"}
    K -- "No" --> Q["Build Audit & Drift Report"]
    K -- "Yes" --> L{"DRY_RUN Safety Gate"}
    L -- "DRY_RUN is true" --> Q
    L -- "DRY_RUN is false" --> M["Render SOP Markdown Payloads"]
    M --> N{"Route CREATE vs UPDATE/FLAG"}
    N -- "CREATE" --> O["Create Notion SOP Page"]
    N -- "UPDATE or ARCHIVE_CANDIDATE" --> P["Update Notion SOP Page Metadata"]
    O --> R["Aggregate Mutation Outcomes"]
    P --> R
    R --> Q
    Q --> S["Post Drift Summary to Slack"]
```

### Stage-by-Stage Node Breakdown

1. **Triggers (`Schedule Drift Audit Trigger`, `Manual / Webhook Drift Trigger`)**
   - `Schedule Drift Audit Trigger` runs every 6 hours (`0 */6 * * *`) to catch unannounced CRM schema or routing edits.
   - `Manual / Webhook Drift Trigger` exposes a header-authenticated POST webhook (`hubspot-notion-sop-drift-sync`) for on-demand CI/CD or RevOps change-management invocations.

2. **Config & Safety Normalization (`Normalize Runtime Config`, `Validate Config & Safety Flags`, `Handle Missing Config or Guard Halt`)**
   - Reads environment variables with safe fallbacks (`DRY_RUN=true`, `SANDBOX_MODE=true`, `TARGET_ENV=sandbox`, `MAX_NOTION_MUTATIONS_PER_RUN=25`) and generates a unique `RUN_ID`.
   - Verifies `NOTION_SOP_DATABASE_ID` is non-empty and not equal to the placeholder `YOUR_NOTION_SOP_DATABASE_ID`.
   - Routes invalid or unconfigured invocations to `Handle Missing Config or Guard Halt` so external APIs are not queried with incomplete configuration.

3. **Data Extraction (`Fetch HubSpot Deal Pipelines`, `Fetch HubSpot Ticket Pipelines`, `Fetch HubSpot Contact Properties`, `Fetch HubSpot Routing Flows`, `Merge HubSpot Snapshot Sources`)**
   - Pulls deal pipelines (`/crm/v3/pipelines/deals`), ticket pipelines (`/crm/v3/pipelines/tickets`), contact properties (`/crm/v3/properties/contacts`), and automation flows (`/automation/v4/flows`).
   - Uses `onError: continueErrorOutput` on every HTTP call and merges outputs in `Merge HubSpot Snapshot Sources`.

4. **Normalization, Fingerprinting & Drift Detection (`Normalize HubSpot Config Snapshot`, `Query Existing Notion SOP Pages`, `Detect Config vs Notion Drift`)**
   - Filters contact properties to `WATCHED_ENUM_PROPERTIES`, excludes hidden options, skips `zzz_TEST_` items, and filters flows matching routing/assignment/territory/lead-status patterns.
   - Assigns each item a deterministic `sopKey` and computes an 8-character hex FNV-1a `fingerprint`.
   - Queries the target Notion SOP database (`POST /v1/databases/{database_id}/query`) and classifies each record as `CREATE`, `UPDATE`, or `ARCHIVE_CANDIDATE`, capping mutations at `MAX_NOTION_MUTATIONS_PER_RUN`.

5. **Gated Mutation & Reporting (`Any Drift Detected?`, `DRY_RUN Safety Gate`, `Render SOP Markdown Payloads`, `Route CREATE vs UPDATE/FLAG`, `Create Notion SOP Page`, `Update Notion SOP Page Metadata`, `Aggregate Mutation Outcomes`, `Build Audit & Drift Report`, `Post Drift Summary to Slack`)**
   - Bypasses Notion write nodes when no drift is detected or when `DRY_RUN` is `true`, routing straight to `Build Audit & Drift Report`.
   - When `DRY_RUN` is `false`, renders formatted Markdown summaries, creates new pages via `POST /v1/pages`, updates existing page properties via `PATCH /v1/pages/{page_id}`, aggregates outcomes, and posts a drift summary to Slack.

## Prerequisites & Required Scopes / Credentials

### n8n & Runtime Requirements
- **n8n Version:** Self-hosted or cloud n8n v1.40+ with Code node (JavaScript) and HTTP Request node v4.2+ support.
- **Environment Variables:** Configure variables in your n8n environment or `.env` file before running live mutations.
- **Notion Database Schema:** Your target Notion database (`NOTION_SOP_DATABASE_ID`) must include the following properties:
  - `Name` (`Title`)
  - `SOP_Key` (`Rich text`)
  - `Category` (`Select` with options: `pipeline_stage`, `property_enum`, `lead_routing`, `deprecated_config`)
  - `Sync_Status` (`Select` with options: `Synced`, `Needs Review`)
  - `Config_Fingerprint` (`Rich text`)

### Required API Scopes & Credentials
- **HubSpot Private App Token (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`):**
  - `crm.schemas.deals.read` (read deal pipelines and stages)
  - `crm.schemas.tickets.read` (read ticket pipelines and stages)
  - `crm.schemas.contacts.read` (read contact properties and enum options)
  - `automation` (read workflow/flow metadata)
- **Notion Integration Token (`YOUR_NOTION_CREDENTIAL` / `YOUR_NOTION_CREDENTIAL_ID`):**
  - Read content and database entries (`Query Existing Notion SOP Pages`)
  - Insert pages (`Create Notion SOP Page`) and update page properties (`Update Notion SOP Page Metadata`)
  - Explicit share access granted to the target Notion SOP database.
- **Slack Bot Token (`YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID`):**
  - `chat:write` and `chat:write.public` (or invite the bot to `YOUR_SLACK_CHANNEL_NAME`).

### Pre-Run Checklist
- [ ] Replace `YOUR_HUBSPOT_CREDENTIAL_ID`, `YOUR_NOTION_CREDENTIAL_ID`, and `YOUR_SLACK_CREDENTIAL_ID` (or bind credentials in the n8n UI after importing `workflow.json`).
- [ ] Confirm `DRY_RUN=true` and `SANDBOX_MODE=true` for initial validation.
- [ ] Verify the target Notion database has all five required property names and types (`Name`, `SOP_Key`, `Category`, `Sync_Status`, `Config_Fingerprint`).
- [ ] Confirm test/sandbox records in HubSpot use a `zzz_TEST_` prefix if they should be excluded from SOP drift tracking.

## Quick Start & Staged Go-Live Steps

### Step 1: Import the Workflow & Set Safe Defaults
1. Import `workflow.json` into your n8n instance (`Workflows` -> `Import from File`).
2. Bind your HubSpot, Notion, and Slack credentials in the corresponding HTTP Request and Slack nodes.
3. Keep `DRY_RUN=true` and `SANDBOX_MODE=true` during initial testing.

### Step 2: Run a Dry-Run via Webhook or Schedule
Trigger the webhook endpoint (`POST https://your-n8n-instance.example/webhook/hubspot-notion-sop-drift-sync`) with a synthetic test payload:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-notion-sop-drift-sync" \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Auth: YOUR_WEBHOOK_HEADER_TOKEN" \
  -d '{
    "triggerSource": "ci-drift-check",
    "reason": "zzz_TEST_pipeline_stage_audit"
  }'
```

Inspect the output of `Detect Config vs Notion Drift` and `Build Audit & Drift Report`. Because `DRY_RUN` is `true`, no pages are created or modified in Notion, and the report status will show `DRY_RUN_SIMULATED`.

### Step 3: Stage Live Writes with a Low Mutation Cap
1. Set `NOTION_SOP_DATABASE_ID` to your non-production or staging SOP database ID.
2. Set `MAX_NOTION_MUTATIONS_PER_RUN=5` and `DRY_RUN=false` in a staging environment (`TARGET_ENV=staging`).
3. Execute one manual run and verify that newly created or updated Notion pages carry the expected `SOP_Key`, `Category`, `Sync_Status`, and `Config_Fingerprint`.

### Step 4: Promote to Production Schedule
1. Once staging results are verified, point `NOTION_SOP_DATABASE_ID` to your production RevOps SOP database and set `TARGET_ENV=production`.
2. Set `DRY_RUN=false`, `SANDBOX_MODE=false`, and tune `MAX_NOTION_MUTATIONS_PER_RUN` (for example `25`).
3. Activate `Schedule Drift Audit Trigger` and monitor Slack summaries in `SLACK_ALERT_CHANNEL`.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Description & Operational Behavior |
| --- | --- | --- | --- |
| `DRY_RUN` | `boolean` | `true` | When `true`, detects drift and builds reports without calling Notion create/update endpoints. |
| `SANDBOX_MODE` | `boolean` | `true` | Records sandbox posture in run metadata and Slack reports; keep `true` until live rollout is approved. |
| `TARGET_ENV` | `string` | `sandbox` | Environment label (`sandbox`, `staging`, or `production`) included in audit and Slack reports. |
| `NOTION_SOP_DATABASE_ID` | `string` | `YOUR_NOTION_SOP_DATABASE_ID` | Target Notion database ID storing SOP pages. Workflow halts if left at placeholder or empty. |
| `NOTION_STATE_PAGE_ID` | `string` | `YOUR_NOTION_STATE_PAGE_ID` | Optional Notion state/runbook anchor page ID carried in normalized runtime configuration. |
| `SLACK_ALERT_CHANNEL` | `string` | `YOUR_SLACK_CHANNEL_NAME` | Slack channel name receiving drift and execution summary messages. |
| `MAX_NOTION_MUTATIONS_PER_RUN` | `number` | `25` | Maximum number of Notion drift actions (`CREATE`, `UPDATE`, `ARCHIVE_CANDIDATE`) processed per run. |
| `WATCHED_ENUM_PROPERTIES` | `string` | `hs_lead_status,lead_source_tier,lifecycle_routing_queue,deal_qualification_status` | Comma-separated HubSpot contact property internal names monitored for enumeration drift. |

## Data / Payload / Field / Assertion Reference

### Canonical Normalized Record Schema
Each extracted HubSpot item is normalized into one of three categories before hashing:

- **`pipeline_stage`** (`sopKey`: `pipeline:<deals|tickets>:<pipelineId>`)
  - Includes `objectType`, `pipelineId`, `pipelineLabel`, `archived`, and `stages` (sorted by `displayOrder`, containing `id`, `label`, `displayOrder`, `probability`, and `isClosed`).
- **`property_enum`** (`sopKey`: `enum:contacts:<propertyName>`)
  - Includes `objectType` (`contacts`), `propertyName`, `propertyLabel`, `type`, and visible `options` (sorted by `displayOrder`, containing `value`, `label`, and `displayOrder`).
- **`lead_routing`** (`sopKey`: `routing:flow:<flowId>`)
  - Includes `objectType`, `flowId`, `flowName`, `isEnabled`, and `updatedAt` for flows whose names match routing, assignment, ownership, round-robin, territory, or lead-status patterns.

### Sample Drift Report Output

```json
{
  "runId": "run_1764580200000_k9p2x1",
  "dryRun": true,
  "sandboxMode": true,
  "targetEnv": "sandbox",
  "extractedAt": "2026-12-01T09:50:00.000Z",
  "totalHubSpotTracked": 6,
  "totalNotionTracked": 5,
  "totalDriftDetected": 2,
  "truncatedCount": 0,
  "processedCount": 2,
  "status": "DRY_RUN_SIMULATED",
  "driftItems": [
    {
      "action": "UPDATE",
      "sopKey": "pipeline:deals:default",
      "category": "pipeline_stage",
      "title": "[SOP] PIPELINE_STAGE · Sales Pipeline",
      "previousFingerprint": "3a91c04e",
      "currentFingerprint": "8f44d219"
    },
    {
      "action": "CREATE",
      "sopKey": "enum:contacts:lead_source_tier",
      "category": "property_enum",
      "title": "[SOP] PROPERTY_ENUM · Lead Source Tier",
      "previousFingerprint": null,
      "currentFingerprint": "c17b09a2"
    }
  ]
}
```

## Error Handling, Rate Limits & Edge Cases

- **HTTP 429 (Rate Limits) & 5xx Transient Errors:** All HubSpot and Notion HTTP Request nodes enable built-in retry (`maxTries: 4`, `waitBetweenTries: 2000`) and a `15000ms` request timeout. If retries are exhausted, `onError: continueErrorOutput` prevents an unhandled workflow crash so remaining branches can still report diagnostic state.
- **Partial HubSpot Endpoint Failures:** If one HubSpot endpoint (such as automation flows on a lower tier) returns an error or empty collection, `Merge HubSpot Snapshot Sources` and `Normalize HubSpot Config Snapshot` still process available pipeline and property data rather than failing the entire audit.
- **Empty or Malformed Inputs:** If `NOTION_SOP_DATABASE_ID` is missing or still set to `YOUR_NOTION_SOP_DATABASE_ID`, `Validate Config & Safety Flags` routes to `Handle Missing Config or Guard Halt`. If Notion returns zero pages, all tracked HubSpot items evaluate cleanly as `CREATE` candidates (subject to `DRY_RUN` and `MAX_NOTION_MUTATIONS_PER_RUN`).
- **Concurrency & Mutation Caps:** Scheduled runs every 6 hours and manual webhook triggers can overlap if triggered close together; keep `MAX_NOTION_MUTATIONS_PER_RUN` conservative and review `truncatedCount` in the report whenever drift exceeds the cap.
- **Rollback & Cleanup:** Because Notion SOP updates update `Sync_Status` and `Config_Fingerprint` rather than permanently deleting pages, you can revert unwanted changes in Notion Page History or restore a prior `Config_Fingerprint` value and re-run the sync after fixing HubSpot configuration. Any test entities prefixed with `zzz_TEST_` should be removed from HubSpot and Notion before production runs.

## Troubleshooting

| Symptom | Likely Cause | Fix / Resolution |
| --- | --- | --- |
| Workflow stops at `Handle Missing Config or Guard Halt` | `NOTION_SOP_DATABASE_ID` is empty or still set to `YOUR_NOTION_SOP_DATABASE_ID`. | Set `NOTION_SOP_DATABASE_ID` to a valid Notion database ID in your environment or workflow config. |
| No Notion pages are created even after HubSpot edits | `DRY_RUN` is `true`, or `Any Drift Detected?` evaluated to `false`. | Confirm `DRY_RUN=false` for live writes and verify the edited property is listed in `WATCHED_ENUM_PROPERTIES` and not prefixed with `zzz_TEST_`. |
| HubSpot pipeline or property request returns `401` / `403` | HubSpot private app token is missing required read scopes or credential binding is invalid. | Grant `crm.schemas.deals.read`, `crm.schemas.tickets.read`, `crm.schemas.contacts.read`, and `automation` scopes on your HubSpot app and re-select the credential. |
| Notion query or page write returns `400` / `404` | Notion integration is not shared with the database, or database property names do not match (`SOP_Key`, `Category`, `Sync_Status`, `Config_Fingerprint`). | Share the database with your Notion integration and align property names and types with the required schema. |
| Slack node fails to post summary message | Bot token lacks `chat:write` or is not added to `SLACK_ALERT_CHANNEL`. | Add `chat:write` scope, invite the bot to `YOUR_SLACK_CHANNEL_NAME`, and verify `SLACK_ALERT_CHANNEL`. |

## Repository Layout

```text
n8n-hubspot-notion-sop-runbook-drift-sync-generator/
├── workflow.json                 # Importable n8n workflow with guardrails, diffing, and gated Notion/Slack sync
├── README.md                     # Full engineering documentation, architecture diagrams, and operational guide
├── DISCLAIMER.md                 # Standalone liability limitation and automation risk disclaimer
├── LICENSE                       # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md                  # Release history in Keep a Changelog format starting at v1.0.0
├── .env.example                  # Placeholder environment variable template
├── .gitignore                    # Git ignore rules for secrets, local artifacts, and OS/editor files
└── examples/
    └── sample-output.md          # Sanitized sample drift report, Slack summary, and Notion SOP preview
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-notion-sop-runbook-drift-sync-generator`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
