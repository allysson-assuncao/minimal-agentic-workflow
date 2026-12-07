---
name: session-handoff
description: Produces token-compressed IDE handoff artifacts for resuming work in a fresh chat or fork, or crafts standalone declarative English execution prompts on request. Use when closing a long phase, switching chats without context drift, preparing a parallel fork, or drafting an execution prompt for another session.
---

# Session Handoff

## Scope

Exclude automatic dispatch of execution agents and exclude writing `prompt-*.md` files into the repository root unless explicitly requested by the user.

## Workflow

1. Inspect live workspace state: run `git branch --show-current`, `git status --short`, and `git log -n 5 --oneline`; inventory relevant IDE artifacts and closed decisions from the current conversation.
2. Select mode and draft output:
   - Handoff artifact mode (default): write a compact IDE artifact (< 60 lines) capturing objective, current Git state, closed decisions and invariants, exact next step, and verification commands so a fresh chat or fork resumes cleanly.
   - Execution prompt mode (on explicit request): write a declarative English prompt stating goal, context, constraints, scope boundaries, and verification commands without micromanaging line numbers or instructing the agent to read `AGENTS.md` or `SKILL.md`; deliver in chat or an IDE artifact unless a repository file path was explicitly requested.
3. Verify parity and density: compress phrasing to eliminate filler while confirming every branch name, file path, constraint, invariant, and verification command remains intact.

## Rules

- Never trigger or launch another execution agent automatically with the generated handoff or prompt.
- Never overwrite an existing handoff or prompt file without confirming or adding a distinct suffix.
- Write standalone execution prompts in English; match the user's conversation language for handoff summaries unless English is requested.

## Output

For Handoff artifact mode, include these sections in order: Objective, Current State (branch, commits, pending files, key artifacts), Closed Decisions and Invariants, Next Concrete Step, and Verification Commands.
