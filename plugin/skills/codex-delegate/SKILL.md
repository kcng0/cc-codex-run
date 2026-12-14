---
name: codex-delegate
description: Policy for handing implementation and pre-commit review to Codex — what each task must contain and how to weigh what comes back. Use before dispatching either to Codex, including when the user has already asked for it, and when deciding whether a piece of work should go to Codex.
---

# Handing work to Codex

Dispatch through the `codex` skill. User or project instructions decide what goes to Codex; by default it handles modules with a fixed interface contract and pre-commit review.

## The contract

Every task is bounded by the **contract**: the user's goal, non-goals, and decisions (plus a spec path if one exists). Anything reaching past it goes to the user as a decision. Put only task-specific details in the task file and point to `AGENTS.md` / `CLAUDE.md` for repo setup and commands.

## Implementation

1. **Match task weight to the slice.** For a PR-sized feature or refactor, include the contract, real entry point, and 3–5 coordinator-written **acceptance scenarios** (input, entry point, expected result), plus interface contracts and file ownership when needed. For small fixes or follow-ups, keep it brief: the change, constraints, and check.
   For foundational designs other modules build on, run `critic` once beforehand to check scope, reuse, and design fit.
2. **Keep each turn focused.** Use `implement`, one PR-sized slice per new thread; dispatch independent slices in parallel. Explicitly allow read-only subagents in the task file when wide search helps, keeping edits in the main thread. Have Codex run targeted checks (the acceptance scenarios plus fast static checks), and run the full repo gate once yourself before merging. Rely on the role's default report and `codex-run`'s saved `report.md`, adding only task-specific report items.
3. **Verify and integrate.** Read the diff, exercise the real entry point once yourself, then integrate. Send any failing scenario back to the same thread as a fix.

## Pre-commit review

1. Run one review per batch of non-trivial changes via `codex`'s Review section, passing the contract and known risk areas in the focus file so settled trade-offs stay settled.
2. **Triage by real impact.** **Blockers** are contract violations, broken correctness, or real data/security failure at the authoritative boundary. Everything else (secondary edge cases, transient state, polish) is **non-blocking**: list it for the user and keep moving. Findings beyond the contract go to the user as decisions.
3. **Fix by root cause.** Fix confirmed blockers (verify doubtful ones against the code; note dismissed findings and why), preferring removal or narrowing of mechanisms over adding new ones.
4. **Close the loop directly.** Verify fixes by reading the fix diff to confirm each blocker is resolved. Reserve a second review for structural rewrites, scoped strictly to whether the original blockers now hold. If a fix introduces new blockers, step back—rethink the root cause on a new thread or align with the user.
