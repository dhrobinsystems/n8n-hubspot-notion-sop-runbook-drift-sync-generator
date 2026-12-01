# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Added
- Initial release of `n8n-hubspot-notion-sop-runbook-drift-sync-generator` (`workflow.json`).
- Scheduled cron trigger (`0 */6 * * *`) and header-authenticated manual/webhook trigger.
- Runtime configuration normalization, safety flag defaults (`DRY_RUN=true`, `SANDBOX_MODE=true`), and precondition validation guard.
- Parallel HubSpot metadata extraction for deal pipelines, ticket pipelines, watched contact enumeration properties, and routing flows.
- Canonical normalization with deterministic `sopKey` identifiers and FNV-1a configuration fingerprints.
- Drift comparison against Notion SOP database entries (`CREATE`, `UPDATE`, and `ARCHIVE_CANDIDATE`) with `MAX_NOTION_MUTATIONS_PER_RUN` enforcement.
- Gated Notion page creation and metadata updates plus structured JSON and Slack summary reporting.
- Full engineering documentation (`README.md`), standalone risk disclaimer (`DISCLAIMER.md`), MIT `LICENSE`, `.env.example`, `.gitignore`, and sanitized sample output (`examples/sample-output.md`).