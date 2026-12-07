---
name: git-workflow
description: Stages atomic commits and testable intermediate checkpoints with structured Conventional Commits, names branches, drafts pull requests from full branch deltas, and investigates code history via Git archaeology. Use when committing changes, splitting mixed diffs, creating branches, drafting PRs, or tracing legacy code intent through Git history.
---

# Git Workflow

## Scope

Execute only the Git operation requested by the user; never impose branching workflows, merge or rebase strategies, or unprompted remote push sequences.

## Workflow

1. Inspect repository state: run `git status --short`, `git diff`, `git diff --cached`, and `git log -n 5 --oneline` to inventory pending changes, infer established `<scope>` names, and spot untracked secrets or build artifacts.
2. Route by requested operation:
   - Staging and committing: split unrelated changes (`refactor` vs `feat`, tooling vs behavior) into atomic commits or green, testable intermediate checkpoints for multi-step work; stage explicit paths via `git add <path>` (or patch hunks when mixed in 1 file) and draft the message strictly from `git diff --cached`.
   - Branch naming: choose the primary `<type>` matching work intent and format the name per `## Rules`.
   - Pull request drafting: inspect `git log <base>..HEAD` and `git diff <base>...HEAD` to synthesize the full branch delta covering motivation, key changes, preserved invariants, and verification.
   - History archaeology: inspect `git log -n 10 --oneline -- <path>`, `git log -S "<symbol>" --oneline`, `git log -L <start>,<end>:<path>`, `git log --grep="<term>"`, and `git show --stat <sha>` to recover original intent and invariants before altering non-obvious or legacy code; delegate to native `research` if investigation spans many commits or modules.
3. Verify index hygiene and post-state: confirm staged paths exclude `.env`, keys, tokens, credentials, and build outputs before committing, then run `git status --short` afterward to confirm expected working-tree state.

## Rules

- Allowed types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, `ci`, `chore`, `style`, `revert`.
- Commit and PR title pattern: `<type>(<scope>): <summary>` (`scope` optional; append `!` before `:` for breaking changes).
- Branch pattern: `<type>/<kebab-case-summary>` or `<type>/<ticket>-<kebab-case-summary>` (lowercase alphanumeric and hyphens only, <= 5 words).
- Subject phrasing: write commit and PR subjects in English lowercase imperative (`add`, `fix`, `remove`), <= 8 words, with no trailing period.
- Structured rationale body: omit the body for self-explanatory diffs; for non-trivial behavioral, architectural, or root-cause changes, leave 1 blank line after the subject and add 3 to 6 concise lines covering motivation ("why"), preserved invariants or rejected trade-offs, and verification performed; declare breaking changes with `BREAKING CHANGE: <description>`.
- Command safety: never run blind `git add .` or `git add -A`; never pass `--no-verify` unless explicitly requested; never run destructive history rewrites (`git push --force`, `git reset --hard`) on shared branches (`main`, `master`, `develop`); use `--force-with-lease` only when asked to force-push an owned feature branch; create WIP commits only when explicitly requested and remind to squash or reword before merge.

## Examples

- Commit: Good: `feat(auth): add refresh token rotation` -> Bad: `Updated files`, `fix: Fixed login bug.`, `wip`
- Branch: Good: `feat/jwt-refresh-rotation`, `fix/142-cart-null-total` -> Bad: `FixBug`, `feature/new_login_page`
