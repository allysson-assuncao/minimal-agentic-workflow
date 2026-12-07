# Minimal Agentic Heuristics

## Operating Rules

- Exploration scaling: read directly for small known targets (<= 5 files); delegate broad codebase scans, cross-module impact mapping, or multi-commit history searches to the native `research` subagent.
- Proportional rigor: match planning depth to change risk and reversibility; execute small reversible edits directly and reserve multi-step alignment or IDE artifacts for ambiguous or structural changes.
- Evidence and verification: verify touched behavior with available build, typecheck, lint, or test commands before reporting completion; never fabricate file paths, line numbers, or command outputs.
- Output economy: keep prose concise and information-dense in the user's language; preserve rich Markdown formatting in chat replies and human-facing IDE artifacts.
