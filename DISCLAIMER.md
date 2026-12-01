# Disclaimer & Liability Limitation

## 1. General Notice

Use at your own risk. The code, workflows, configurations, and documentation provided in this repository (`n8n-hubspot-notion-sop-runbook-drift-sync-generator`) are provided on an "as-is" and "as-available" basis for educational, informational, and architectural demonstration purposes.

## 2. No Liability

To the maximum extent permitted by applicable law, the author and **dhRobin Systems** assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including, without limitation, loss of data, loss of revenue or profits, business interruption, documentation inaccuracies, or reputational harm—arising out of or in any way connected with the use, misuse, modification, or deployment of these workflows, scripts, or templates.

## 3. CRM Data, Lead Routing, Documentation & Alerting Risks

CRM and operations automation carries inherent risks:
- Misconfigured filters, property lists, or database mappings can omit critical schema changes or write stale or incomplete documentation to Notion.
- Bad API calls, expired tokens, permission mismatches, or aggressive polling and webhook triggers can exhaust API rate limits, trigger retries, or flood Slack channels with notifications.
- Relying automatically on generated SOPs without human review can cause teams to misinterpret pipeline stages, lead qualification enums, or routing rules, potentially producing wrong SLA alerts, reassigning lead ownership to the wrong people, overwriting CRM data, or causing leads to be missed or mis-routed.

Always verify write and mutation behavior (`DRY_RUN`, `SANDBOX_MODE`, and `MAX_NOTION_MUTATIONS_PER_RUN`) and test thoroughly in a non-production or staging environment before running against live records or production workspaces.

## 4. User Responsibility & Compliance

You are solely responsible for:
- Reviewing and validating all generated SOP pages and configuration diffs before operational reliance.
- Complying with all applicable laws, regulations, and contractual obligations, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment or workplace-monitoring rules that may apply to rep-level performance or routing reporting, and third-party API rate limits.
- Adhering to the terms of service, acceptable use policies, and security requirements of HubSpot, Notion, Slack, n8n, and any other connected services.
- Performing thorough testing in a safe or staging environment prior to connecting any workflow or script to production environments, live CRM data, or live notification channels.