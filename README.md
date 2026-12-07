# Minimal Agentic Workflow

A lightweight, non-intrusive **global** plugin for Google Antigravity (IDE Standalone, Antigravity 2.0, and `agy` CLI). It packages high-signal engineering workflows as on-demand skills with minimal always-on overhead—preserving the autonomy of modern Gemini reasoning models and the native Orchestrator.

## Philosophy

- **Zero rigid locks:** No mandatory `openspec/` ceremonies, no `HARD STOP` barriers on small tasks, and no redundant custom subagents or synchronous hooks competing with native Antigravity tools (`research`, `run_workflow`, `/plan`, `/grill-me`, Terminal Sandbox).
- **Proportional rigor:** Match planning and verification depth to change risk and reversibility.
- **Git & IDE-native continuity:** Replace heavy spec archives and temporary change folders with structured Git history, atomic checkpoints, IDE artifacts, and compact session handoffs.
- **Progressive disclosure:** Only concise skill descriptions load per turn; full playbooks load strictly on demand.

## Contents

### Always-On Rules

- [`rules/AGENTS.md`](./rules/AGENTS.md) — 4 non-blocking operational heuristics (<= 15 lines): exploration scaling (`research` vs. direct reads), proportional rigor, objective verification, and output economy.

### On-Demand Skills (9)

| Skill | Purpose |
| :--- | :--- |
| [`discovery-align`](./skills/discovery-align/SKILL.md) | Dual-mode pre-implementation alignment: feature/architecture trade-offs + technology selection (`search_web`) via interactive `/grill-me`, persisting proportionally to chat, IDE artifacts, or optional short ADRs. |
| [`clean-code`](./skills/clean-code/SKILL.md) | Flat control flow, precise domain naming, 3-use abstraction threshold, pure-vs-I/O separation, and behavioral tests acting as executable specs. |
| [`git-workflow`](./skills/git-workflow/SKILL.md) | Atomic commits and green intermediate checkpoints with structured Conventional Commits (*Why / Invariants / Verified*), branch naming, full-delta PR drafts, and Git history archaeology. |
| [`bug-triage`](./skills/bug-triage/SKILL.md) | Stack-agnostic bug clustering, verified root-cause analysis (`file:line`), sibling ripple-effect scanning, and legacy data/compatibility assessment. |
| [`quality-audit`](./skills/quality-audit/SKILL.md) | 6-dimension audit (DB/I/O, memory, resilience, code/tests, observability, hot-path security), infra/blast-radius checks, Go-Live verdict, and optional stack-adapted performance test plans. |
| [`session-handoff`](./skills/session-handoff/SKILL.md) | Compact IDE handoff artifacts (< 60 lines) for clean chat switches/forks and optional declarative English execution prompts. |
| [`linguistic-economy`](./skills/linguistic-economy/SKILL.md) | Syntactic and lexical compression with 100% invariant parity across LLM artifacts and human-facing text. |
| [`llm-authoring`](./skills/llm-authoring/SKILL.md) | Designs, refactors, and audits LLM-facing artifacts (`SKILL.md`, `AGENTS.md`, prompts) with canonical progressive-disclosure structure and clean delimiter hygiene. |
| [`minimal-ui`](./skills/minimal-ui/SKILL.md) | Strictly opt-in monochrome borderless UI fallback; automatically ignored in projects with an existing design system and requires explicit user approval. |

## Installation (Global)

Install `minimal-agentic-workflow` globally so it is available across all workspaces with minimal context footprint.

### Option 1: Git Clone (Recommended for easy updates)

```bash
git clone https://github.com/allysson-assuncao/minimal-agentic-workflow.git ~/.gemini/config/plugins/minimal-agentic-workflow
```

Update anytime across machines:

```bash
git -C ~/.gemini/config/plugins/minimal-agentic-workflow pull
agy plugin validate ~/.gemini/config/plugins/minimal-agentic-workflow --strict
```

### Option 2: Antigravity CLI

```bash
agy plugin install https://github.com/allysson-assuncao/minimal-agentic-workflow
```

Manage active state from the CLI or Antigravity's **Skills & Customizations** UI:

```bash
agy plugin list
agy plugin enable minimal-agentic-workflow
agy plugin disable minimal-agentic-workflow
```

## Coexistence with Workspace Plugins (e.g., SDD)

Antigravity enforces **workspace containment** (`.agents/plugins/` and `.agents/plugins.json` cannot load paths or symlinks outside the repository root), and global plugin toggles in `~/.gemini/config/config.json` apply machine-wide.

To combine this global toolkit with project-specific governance (such as a workspace-scoped SDD plugin like `agentic-dev-workflow`):

1. Keep `minimal-agentic-workflow` installed **globally** (`~/.gemini/config/plugins/`).
2. Add specialized workflow plugins **per repository** inside `.agents/plugins/` using `git subtree` so every teammate receives them automatically on `git clone`:

```bash
git subtree add --prefix=.agents/plugins/agentic-dev-workflow <sdd-plugin-repo-url> main --squash
```

Update a workspace subtree plugin later:

```bash
git subtree pull --prefix=.agents/plugins/agentic-dev-workflow <sdd-plugin-repo-url> main --squash
```

All 9 skill names in `minimal-agentic-workflow` are intentionally disjoint from `sdd-*` skill names to prevent silent collisions.

## Validation

Validate the plugin strictly against Antigravity's native loader:

```bash
agy plugin validate . --strict --json
```

## Attribution

Core patterns in `clean-code`, `git-workflow`, `linguistic-economy`, `llm-authoring`, and `minimal-ui` build upon and extend the open skill specifications published at [moimanu.github.io/skills](https://moimanu.github.io/skills/).

## License

[MIT](./LICENSE)
