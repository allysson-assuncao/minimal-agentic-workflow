---
name: discovery-align
description: Investigates ambiguous feature scopes, structural refactors, or undecided technology choices, compares trade-offs, and aligns decisions interactively via /grill-me before coding. Use when starting a new feature with open questions, evaluating libraries or architectures, or aligning on an implementation approach.
---

# Discovery and Alignment

## Scope

Exclude trivial localized edits with clear requirements and exclude source code mutations during discovery.

## Workflow

1. Detect mode and inspect context: read directly for <= 5 known files or manifests; delegate broad repository mapping or monorepo scans to the native `research` subagent.
2. Evaluate options by mode:
   - Architecture or feature mode: map existing patterns, data flows, and side effects, then propose 2 to 3 concrete approaches with trade-offs and a clear recommendation.
   - Technology selection mode: extract runtime and dependency constraints from project manifests, run `search_web` for current ecosystem options, and compare 2 to 4 candidates on compatibility, maintenance and security posture, and developer experience.
3. Align interactively: walk down pending decisions using `ask_question` one focused question at a time, placing the recommended option first with "(Recommended)", until all material ambiguities resolve.
4. Persist proportionally: keep small alignments in chat; write a structured IDE artifact for multi-step plans; create a concise repository ADR under `docs/adr/NNNN-<topic>.md` or update a short repository `AGENTS.md` only when the user approves capturing irreversible architectural decisions or cross-service invariants.
5. Verify readiness: confirm chosen approach, explicit scope boundaries, edge-case handling, and verification criteria before transitioning to implementation.

## Rules

- Never edit production source files during investigation or alignment.
- Never force `openspec/` scaffolding or write standalone files in the repository root unless explicitly requested.
- Match the user's conversation language in chat summaries, questions, and human-facing artifacts.
