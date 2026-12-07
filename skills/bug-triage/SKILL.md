---
name: bug-triage
description: Clusters bug lists or QA reports by domain proximity and root-cause hypothesis, verifies root causes, scans sibling code for systemic ripple defects, assesses legacy data compatibility, and produces a prioritized fix plan. Use when triaging a bug list, investigating recurring defects, or planning multi-bug remediation.
---

# Bug Triage

## Scope

Strictly investigate and plan remediation; exclude direct production code edits or database migrations during triage.

## Workflow

1. Cluster and prioritize: group all reported bugs by module proximity and shared root-cause hypothesis, then rank clusters sequentially (`001`, `002`, ...) by severity, user impact, and technical dependency.
2. Investigate each cluster: inspect directly for <= 5 known files or fan out native `research` subagents per cluster across broad codebases to verify:
   - Confirmed root cause with exact `file:line` evidence, challenging initial hypotheses when code proves otherwise.
   - Systemic ripple effects: scan sibling endpoints, handlers, filters, or components for identical latent defects.
   - Legacy impact: check whether persisted records, schemas, cached payloads, or older clients require data migrations, backfills, or defensive fallbacks.
   - Regression targets: identify the exact automated test cases needed to reproduce each defect and guard legacy compatibility.
3. Deliver triage plan and gate edits: present the prioritized Triage Matrix in an IDE artifact (or chat for 1 to 2 bugs), explicitly flag any non-reproducible or ambiguous item for clarification, and wait for user approval before modifying code.

## Rules

- Assign every reported bug to exactly 1 cluster; never drop items silently.
- Cite only verified `file:line` locations; never fabricate root causes or assume stack-specific migration tools not present in the workspace.
- Never force `openspec/changes/` scaffolding unless the user explicitly requests SDD specs.

## Output

For each ordered cluster (`001`, `002`, ...), report: priority, grouped bugs, confirmed root cause (`file:line`), sibling ripple defects found, legacy data or compatibility strategy, regression test plan, and impacted files.
