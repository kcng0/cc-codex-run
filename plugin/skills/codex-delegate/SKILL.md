---
name: codex-delegate
description: Policy for handing implementation and pre-commit review to Codex — what each task must contain and how to weigh what comes back. Use before dispatching either to Codex, including when the user has already asked for it, and when deciding whether a piece of work should go to Codex.
---

# Handing work to Codex

Both cases dispatch through the `codex` skill. The user's or project's instructions decide what goes to Codex; by default it takes modules whose interface contract is fixed (work judged by look and feel, such as UI, stays with you) and pre-commit review.

## The contract

Every task file carries the **contract**: the user's goal, non-goals and decisions, in their words, plus a path to the spec when one exists. It bounds the work. A design, fix or finding that reaches past it goes to the user as a decision; each guarantee nobody asked for is new surface for the next round of fixes.

Task files carry what is particular to the task and point to the rest. How to run the project (servers, databases, test commands) lives in its instruction files (`AGENTS.md`, `CLAUDE.md`), which both agents load on their own; add only what this task needs beyond it, such as which resources it may create. A restated spec or environment costs tokens on every dispatch and goes stale.

## Implementation

1. For a PR-sized feature or refactor, the task file holds the contract, the real entry point that exercises the module, and three to five **acceptance scenarios** drawn from the contract: an input, the entry point it goes through, and the expected result. You write the scenarios, not the implementer, so the expected results come from the contract rather than from the code. Add more for high-risk changes. Add the interface contract (signatures, data shapes, error semantics) when no spec fixes it yet, and file ownership when slices run in parallel. If you cannot fill these in, do the work yourself or ask the user. For small targeted fixes or follow-ups, keep the task short: the specific change, constraints, and verification check—do not wrap it in the full template.

   When the design sets a contract other modules build on, have the `critic` role review it once before dispatching: does it stay within the contract, does the upstream library already do what it builds by hand, does each setting sit at the right level. A flaw found here costs one run; found later, a fix round per module.
2. Use the `implement` role, one PR-sized slice per task on a new thread: a thread that runs for hours rereads its growing context on every call and loses quality as it compacts. When the slice needs wide reading or search, say in the task file that it may hand that to read-only subagents and keep the edits itself; a role cannot grant this. Dispatch independent slices in parallel and keep working. Let Codex run targeted verification (the acceptance scenarios plus fast static/migration checks) rather than slow full-repo test suites inside every implement or follow-up turn; run the full gate once yourself before merging or committing. Do not repeat the role's default report format or ask Codex to write a duplicate report file to `/tmp` (`codex-run` already saves `report.md` and prints short reports inline); list only task-specific report items beyond the role.
3. Read the diff, trigger the real entry point once yourself, then integrate. A scenario that does not hold goes back to the same thread as a fix.

## Pre-commit review

1. Run it once per batch of non-trivial changes, via the `codex` skill's Review section, with the contract and known risk areas in the focus file so decided changes are not reported as defects.
2. Weigh each finding: fix the ones that clearly hold, check doubtful ones against the code, and tell the user which you dismissed and why. One outside the contract is a decision for the user.
3. Hand fixes to an implementer as root causes, and prefer removing or narrowing a mechanism over adding one: fix-introduced findings are how fix loops grow. Record unrelated issues for later.
4. Afterwards check only the fixes (name them in the focus file, or read the fix diff yourself); a fresh review of the whole change always finds something new. Non-blocking findings go to the user as a list. Cap review–fix loops at two rounds: if a fix introduces new findings or a second fix-review round still finds blockers, stop patching—the approach or boundary is wrong. Start a new implementer thread with the root cause, what was tried and why it failed, or escalate to the user.
