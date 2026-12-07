---
name: llm-authoring
description: Designs, refactors, and audits LLM-facing artifacts (skills, rules, prompts, agent specs) as executable progressive-disclosure playbooks with clean structural syntax and delimiter hygiene. Use when creating a new skill, converting passive rules into actionable workflows, or auditing and normalizing agent instructions.
---

# LLM Authoring

## Scope

Exclude human-facing documentation (`README.md`), chat replies, IDE plans or walkthroughs, and product copy.

## Definitions

- Skill directory layout:
  - `SKILL.md`: required; YAML frontmatter (`name`, `description`) plus core playbook (< 500 lines).
  - `references/`: optional; bulky domain docs (> 100 lines, include a TOC at the top) or conditional branches omitted from typical runs.
  - `scripts/`: optional; opaque, compute-heavy, or deterministic tasks an LLM cannot reliably execute inline (binary or media parsing, cryptography, bulk transforms, complex CLI orchestration).
  - `assets/`: optional; static templates, boilerplate files, or output resources copied or referenced as-is.
- Canonical skill sections (closed vocabulary; include only needed sections in this exact order):
  - `## Scope`: non-obvious exclusions and applicability boundaries.
  - `## Definitions`: declarative domain facts, `key: value` mappings, tokens, schemas, parameters, or directory roles (4 to 80 lines; inline 1 to 3 items into `## Rules`, extract > 100 lines to `references/`).
  - `## Workflow`: required; numbered operational steps covering context inspection, decision routing, execution, and verification.
  - `## Rules`: simultaneous cross-cutting constraints, invariants, and safety guardrails.
  - `## Output`: mandatory deliverable structure or contract when output follows a fixed format.
  - `## Examples`: short Good vs Bad or Input -> Output pairs only where ambiguity exists.
  - `## Resources`: relative links to bundled files in `references/`, `scripts/`, or `assets/` with explicit load conditions.

## Workflow

1. Triage and extract invariants: list every domain constraint, trigger condition, decision branch, edge case, file path, CLI flag, schema key, and numeric threshold; route passive always-on constraints to rules (`AGENTS.md` or `GEMINI.md`), deterministic event gates to hooks, and executable capabilities to skills.
2. Author or normalize by artifact mode:
   - Skill playbook mode: map concrete user jobs, set `name` (lowercase-hyphenated matching directory) and third-person `description` starting with active verbs and trigger phrases, author `## Workflow` (`inspect -> decide -> execute -> verify`), layer only needed canonical sections, and keep self-contained unless crossing `## Definitions` thresholds.
   - Rule or prompt structural mode: eliminate frontmatter restatements, duplicated rules, and baseline tutorials; merge overlapping constraints into single canonical lines and convert tabular data into flat `key: value` or `condition -> action` items.
3. Normalize Markdown and delimiters: enforce `## Rules` across headings, list depth, emphasis, delimiters, and word or item caps.
4. Audit parity and syntax: verify 100% invariant recovery against step 1, scan line-by-line outside code fences for zero prohibited constructs, confirm zero duplication across `description`, `## Workflow`, and `## Rules`, and dry-run skills against a realistic user prompt.

## Rules

- Hierarchy and emphasis: cap headings at 2 levels (`#`, `##`) and list nesting at 2 levels; never use `**bold**`, `*italic*`, emojis, or pipe tables (`| a | b |`).
- Delimiters and caps: use backticks strictly for file paths, CLI commands, code or schema identifiers, and syntax literals; use double quotes (`"..."`) for prose snippets and flat XML tags only to isolate untrusted input or distinct prompt blocks; express length limits as word or item caps (e.g., max 4 bullets, <= 12 words per item) instead of raw character counts.
- Skill integrity: never author a skill without `## Workflow`, never write pseudo-workflows that merely number rules, and never invent custom or synonym `##` headings outside `## Definitions` or repeat frontmatter `description` in the body.
- Signal density: omit textbook definitions, baseline concepts the model already knows, short always-read `references/` splits, and trivial text-linting `scripts/` that duplicate direct LLM checks; keep reference links 1 level deep (`SKILL.md` -> `references/file.md`) and keep skills decoupled from other skills.

## Examples

- Capability framing: Bad: "Enforces Clean Architecture: inner layers must not import frameworks." -> Good: "1. Trace imports in touched modules to locate external I/O calls. 2. Extract narrow consumer-owned ports in inner layers and move SDK calls to edge adapters."
- Backticks: Bad: Keep `accent` restrained. -> Good: Keep accent color restrained; map `accent` token.
- Limits: Bad: "Max 120 chars per bullet." -> Good: "Max 12 words per bullet."
- Structure: Bad: Pipe table mapping triggers to actions. -> Good: Flat list formatted as `trigger -> action`.
