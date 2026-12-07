---
name: quality-audit
description: Audits recent diffs or target modules across database I/O, memory, resilience, code and test quality, observability, hot-path security, infra limits, and cross-module blast radius, issuing a verdict and optional stack-adapted performance test plan. Use when reviewing post-implementation changes, hunting performance bottlenecks, or running a pre-release quality check.
---

# Quality Audit

## Scope

Applies to single repositories, monoliths, libraries, frontend apps, and multi-service workspaces. Exclude modifying source files or adding dependencies without explicit user approval.

## Definitions

- Audit dimensions:
  - Database and I/O: N+1 queries, unbounded scans or missing pagination, missing filter or join indexes, blocking I/O in async event loops.
  - Resource and memory: large allocations inside loops, unclosed handles or streams, unbounded caches without TTL or eviction, pool exhaustion.
  - Resilience: missing client or DB timeouts, retries without exponential backoff and jitter, cascading synchronous fan-out, missing circuit breakers.
  - Code quality and tests: nested quadratic loops, high complexity, swallowed exceptions, missing behavioral happy-path or edge-case tests, fragile internal-mock tests.
  - Observability: missing latency or error signals on critical paths, heavy synchronous logging in hot paths, lost trace or correlation IDs.
  - Hot-path security: unbounded request or payload sizes, ReDoS regex patterns, unsafe deserialization, missing input validation or auth checks.
- Verdict criteria:
  - `FAIL`: any `Critical` finding, unmitigated breaking contract or cascading failure risk, or explicit SLA budget breach.
  - `PASS WITH WARNINGS`: zero `Critical` findings, with 1 or more `High` or `Medium` findings or missing infra limits.
  - `PASS`: zero `Critical`, `High`, or `Medium` findings.

## Workflow

1. Detect mode and profile context: check `git diff --name-only` for post-implementation scope (default when recent changes exist) or confirm targeted modules for a general audit; inspect stack manifests and non-secret infra configs (`Dockerfile`, container limits, DB or HTTP pool timeouts, optional SLA budgets).
2. Scale inspection: read directly for <= 5 changed files; invoke native `research` for broad modules or cross-module blast-radius checks when APIs, DTOs, schemas, or message topics changed; use `run_workflow` to fan out parallel audits across 4 or more services.
3. Evaluate and score findings: audit all 6 dimensions and infra limits, recording only verified `file:line` findings ranked by severity (`Critical`, `High`, `Medium`, `Low`), and compute the verdict per `## Definitions`.
4. Recommend actions:
   - On `FAIL` or `PASS WITH WARNINGS`: present the findings matrix and prioritized remediation plan, waiting for user approval before editing code.
   - On `PASS` (or when asked): propose stack-adapted automated performance tests (`k6`, `Gatling`, `Locust`, `JMH`, `pytest-benchmark`, `vitest bench`, `go test -bench`) targeting inspected hot paths; request explicit authorization before adding dependencies or scaffolding tests.

## Rules

- Never inspect secret files (`.env`, `.ssh`, `.aws`, private keys, credentials, tokens).
- Never fabricate `file:line` references, bottlenecks, or benchmark results.
- Match the user's conversation language in audit summaries and IDE artifacts.

## Output

Provide: audit mode and inspected scope, verdict (`FAIL`, `PASS WITH WARNINGS`, or `PASS`), severity-ranked findings with `file:line` evidence and remediation hint, config or blast-radius notes, and inspected hot paths for optional performance testing.
