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
| [`ui-fundamentals`](./skills/ui-fundamentals/SKILL.md) | Universal UI principles (Gestalt grouping, hierarchy, cognitive load, semiotics, responsiveness, accessibility) without forcing a fixed aesthetic, with an opt-in monochrome token fallback in [`references/default-tokens.md`](./skills/ui-fundamentals/references/default-tokens.md). |

## Installation & Multi-Machine Maintenance (Global)

Install `minimal-agentic-workflow` **globally** so it is active across all workspaces with minimal context footprint.

### Option 1: Git Clone (Recommended for Multi-Machine Sync & Contributors)

```bash
git clone https://github.com/allysson-assuncao/minimal-agentic-workflow.git ~/.gemini/config/plugins/minimal-agentic-workflow
```

Update anytime across machines in one command:

```bash
git -C ~/.gemini/config/plugins/minimal-agentic-workflow pull
agy plugin validate ~/.gemini/config/plugins/minimal-agentic-workflow --strict
```

### Option 2: Antigravity CLI (Recommended for Team Consumers)

```bash
agy plugin install https://github.com/allysson-assuncao/minimal-agentic-workflow
```

Manage active state from the CLI or Antigravity's **Skills & Customizations** UI:

```bash
agy plugin list
agy plugin enable minimal-agentic-workflow
agy plugin disable minimal-agentic-workflow
```

## Coexistence with Workspace Plugins (`sdd-agentic-workflow`)

Antigravity enforces **workspace containment** (`.agents/plugins/` and `.agents/plugins.json` cannot load paths or symlinks pointing outside the repository root), and global plugin toggles in `~/.gemini/config/config.json` apply machine-wide.

To combine this global toolkit with formal `openspec/` SDD governance in larger team repositories using [`sdd-agentic-workflow`](https://github.com/allysson-assuncao/sdd-agentic-workflow):

1. Keep `minimal-agentic-workflow` installed **globally** (`~/.gemini/config/plugins/minimal-agentic-workflow`).
2. Add `sdd-agentic-workflow` **per repository** inside `.agents/plugins/` using core Git (`fetch` + `read-tree`, which works on every OS/Git installation without requiring the optional `git-subtree` contrib package; every teammate receives the plugin automatically on `git clone` without `--recursive`):

```bash
git fetch --depth=1 https://github.com/allysson-assuncao/sdd-agentic-workflow.git main
git read-tree --prefix=.agents/plugins/sdd-agentic-workflow/ -u FETCH_HEAD
git commit -m "chore(agents): add sdd-agentic-workflow workspace plugin"
```

Update the workspace SDD plugin later:

```bash
git rm -rf .agents/plugins/sdd-agentic-workflow
git fetch --depth=1 https://github.com/allysson-assuncao/sdd-agentic-workflow.git main
git read-tree --prefix=.agents/plugins/sdd-agentic-workflow/ -u FETCH_HEAD
git commit -m "chore(agents): update sdd-agentic-workflow workspace plugin"
```

*(If your machine has `git-subtree` installed, `git subtree add/pull --prefix=.agents/plugins/sdd-agentic-workflow https://github.com/allysson-assuncao/sdd-agentic-workflow.git main --squash` achieves the same result.)*

**Local-only opt-in (uncommitted):**

```bash
mkdir -p .agents/plugins/sdd-agentic-workflow
rsync -a --delete --exclude='.git' /path/to/sdd-agentic-workflow/ .agents/plugins/sdd-agentic-workflow/
echo ".agents/plugins/sdd-agentic-workflow/" >> .git/info/exclude
```

**Migrating a repository away from `openspec/`:** remove `.agents/plugins/sdd-agentic-workflow/` in a commit. Global `minimal-agentic-workflow` continues operating across all other projects without side effects.

All 9 skill names in `minimal-agentic-workflow` are strictly disjoint from `sdd-*` skill names (`sdd-init`, `sdd-spec-create`, `sdd-spec-validate`, `sdd-spec-status`, `sdd-spec-archive`) to prevent silent collisions.

## Recommended Global User Rules Alignment

Pair this plugin with lean, stack-agnostic user global rules focused on:
- Strict fidelity (no hallucinated dependencies or file paths),
- Proportional planning (plan before ambiguous/structural changes; allow small reversible edits directly),
- Shift-left behavioral testing and defensive security (input validation, environment-injected secrets),
- Your preferred chat response language while keeping LLM artifact files in English.

## Validation

Validate the plugin locally against Antigravity's native loader:

```bash
agy plugin validate . --strict --json
```

Pull requests and pushes to `main` also run automated structural, frontmatter, and collision checks via [`.github/workflows/validate.yml`](./.github/workflows/validate.yml).

## Attribution

Core patterns in `clean-code`, `git-workflow`, `linguistic-economy`, `llm-authoring`, and `ui-fundamentals` build upon and extend the open skill specifications published at [moimanu.github.io/skills](https://moimanu.github.io/skills/).

## License

[MIT](./LICENSE)
