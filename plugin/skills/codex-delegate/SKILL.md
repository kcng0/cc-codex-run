---
name: codex-delegate
description: Policy for handing implementation, independent verification and pre-commit review to Codex — what each task must contain and how to weigh what comes back. Use before dispatching any of these to Codex, including when the user has already asked for it, and when deciding whether a piece of work should go to Codex.
---

# Handing work to Codex

All three cases dispatch through the `codex` skill. The user's or project's instructions decide what goes to Codex; by default it takes modules whose interface contract is fixed (work judged by look and feel, such as UI, stays with you), verification of high-risk changes, and pre-commit review.

## The contract

Every task file carries the **contract**: the user's goal, non-goals and decisions, in their words, plus a path to the spec when one exists. It bounds the work. A design, fix or finding that reaches past it goes to the user as a decision; each guarantee nobody asked for is new surface for counterexamples.

Task files carry what is particular to the task and point to the rest. How to run the project (servers, databases, test commands) lives in its instruction files (`AGENTS.md`, `CLAUDE.md`), which both agents load on their own; add only what this task needs beyond it, such as which resources it may create. A restated spec or environment costs tokens on every dispatch and goes stale.

## Implementation

1. The task file holds the contract and the real entry point that exercises the module. Add the interface contract (signatures, data shapes, error semantics) when no spec fixes it yet, and file ownership when modules run in parallel. If you cannot fill these in, do the work yourself or ask the user.

   When the design sets a contract other modules build on, have the `critic` role review it once before dispatching: does it stay within the contract, does the upstream library already do what it builds by hand, does each setting sit at the right level. A flaw found here costs one run; found later, a fix round per module.
2. Use the `implement` role, one PR-sized slice per task on a new thread: a thread that runs for hours rereads its growing context on every call and loses quality as it compacts. Dispatch independent slices in parallel and keep working. Ask for a report that leads with the outcome and what needs your decision, with details in files it points to.
3. Read the diff, trigger the real entry point once yourself, then integrate.

## Independent verification

1. The task file holds the working directory, the scope (files or diff), the contract, and three to five **acceptance scenarios** drawn from the contract: an input, the real entry point it goes through, and the expected result sourced outside the code. Scenarios aim the verifier at what matters; an open-ended hunt across a large diff spreads its budget over setup and corners. For a small, high-risk change you may also name an input surface to probe. Describe the change by contract and scenarios only, so the verifier forms its own view. Keep code quality for pre-commit review: its findings never run out, so as a pass condition the loop never closes.
2. Pick the verifier from the other provider:
   - **Claude wrote it**: Codex's `check` role on its default model, with `--schema <codex skill dir>/schemas/check.json`.
   - **Codex wrote it**: a fresh Claude subagent (a fork carries your context), prompted with the task file plus the `developer_instructions` of `<codex skill dir>/roles/check.toml`, reporting the fields of `schemas/check.json`. Tell it to run long commands in the foreground in pieces within its Bash timeout, or poll their output: background notifications often never reach a subagent. Without a subagent, use Codex's `check` role on a new thread.
3. Weigh each counterexample. A reachable input, an expected value sourced outside the code and an obvious fix: fix it. Otherwise check it yourself first. One outside the contract is a decision for the user. If it does not hold, take your evidence back to the verifier.
4. A clean result is only as strong as its `coverage`; if the risky part is in `not_covered`, extend the check or tell the user.
5. Hand fixes to an implementer as root causes, and prefer removing or narrowing a mechanism over adding one: fix-introduced counterexamples are how these loops grow. Record unrelated issues for later. Resume the author's thread for a first, local fix; once a fix introduced new counterexamples or two rounds did not converge, start a new implementer thread with the root cause, what was tried and why it failed.
6. Re-verify with the same verifier as a **regression rerun**: the earlier counterexamples with their original inputs, plus the fix diff and what it touches. A fresh audit always finds something new, so rounds stop converging.
7. After two rounds, triage what is still open and give the user your recommendation:
   - core of the contract, count shrinking: another round;
   - introduced by an earlier fix: the approach is wrong; remove or narrow that mechanism on a new implementer thread;
   - a corner no current caller reaches: a contract decision for the user (narrow and fail loudly, keep supporting, or record an issue).

## Pre-commit review

For everyday changes this is the only check. Run it once, via the `codex` skill's Review section, with the contract and known risk areas in the focus file, so decided changes are not reported as defects. Fix findings that clearly hold, check doubtful ones against the code, and tell the user which you dismissed and why. Afterwards check only the fixes; non-blocking findings go to the user as a list.
