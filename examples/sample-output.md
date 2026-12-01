# Sample Drift Sync Output (`examples/sample-output.md`)

Below is a sanitized sample output produced by `Build Audit & Drift Report` and `Post Drift Summary to Slack` during a dry-run audit (`DRY_RUN=true`, `SANDBOX_MODE=true`).

## 1. JSON Audit Report Payload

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