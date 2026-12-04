---
name: codex-delegate
description: Policy for handing implementation, independent verification and pre-commit review to Codex — what each task must contain and how to weigh what comes back. Use before dispatching any of these to Codex, including when the user has already asked for it, and when deciding whether a piece of work should go to Codex.
---

# Handing work to Codex

All three cases dispatch through the `codex` skill.

## Scope

By default Codex takes:

- **Implementation of self-contained modules whose interface contract is already fixed**, typically backend modules (routes, services, data access, CLIs). Work whose correctness depends on look and feel, such as UI, stays with you.
- **Independent verification** and **pre-commit review**.

The user's or project's instructions override this scope. When they widen it (for example, "Codex may do frontend work") or narrow it, follow them.

## Implementation

1. Before dispatching, write these into the task file:
   - the interface contract (routes, signatures, data shapes, error semantics)
   - file ownership
   - the real entry point that exercises the module
   - shared resources: ports, databases, whether dependencies may be installed

   If you cannot fill these in, do the work yourself or ask the user.

   When the design sets a contract other modules will build on (a kernel or shared-library API, a cross-module data shape, a configuration surface), have the `critic` role review the design document once before dispatching. Ask it whether the contract is bounded, whether the upstream library already does what the design builds by hand, and whether each setting sits at the right level (global or per instance). A design flaw found here costs one run; found after implementation, it costs a fix round on every module built on it, and the verifier keeps finding counterexamples in the unbounded parts.
2. Use the `implement` role. Dispatch independent modules in parallel in one message, and keep working on other independent things.
   Ask for a final report you can act on: outcome first, then what needs your decision, with details in files the report points to. Long reports read whole fill your context, and on a multi-day task that context is what you rebuild after every compaction.
3. When results come back, read the diff, trigger the real entry point once yourself, then integrate.

## Independent verification

Use it when the user asks, or when the change is high-risk: schema or data migrations, authentication or permission checks, money or billing calculations, concurrency/locking/idempotency, or incompatible changes to an external API. Ordinary changes do not need it.

1. Write into the task file:
   - the working directory
   - the scope of the change (files or diff)
   - the expected behavior
   - the real entry point, and what the verifier may use to trigger it: a sandbox wide enough, the database, ports, starting a server
   - the design it implements, and the decisions already made with the user: accepted trade-offs and non-goals. Otherwise the verifier reopens them as counterexamples.

   Fill in anything missing before dispatching. Describe the change by its contract and expected behavior. Leave out the author's report and reasoning, any claim that it already passes, and your own verdict, so the verifier forms its own view.

   Keep code-quality review out of the verification task. Quality findings never run out, so making them part of pass/fail keeps the loop open round after round. If the user wants one, run it once at the end (Pre-commit review) and report it as a list.
2. Pick the verifier by who wrote the change. Independence comes mostly from a fresh context and from exercising the real entry point against expected values sourced outside the code. A verifier from a different provider than the author shares fewer blind spots; another model from the same provider adds little.
   - **Claude wrote it** (you or your subagents): use Codex's `check` role on its default model, with `--schema <codex skill dir>/schemas/check.json` (the schema the `codex` skill ships), so the result comes back as structured counterexamples.
   - **Codex wrote it**: dispatch a fresh Claude subagent, not a fork, since a fork carries your context. Its prompt is the task file plus the `developer_instructions` from `<codex skill dir>/roles/check.toml`, and it reports the fields of `<codex skill dir>/schemas/check.json`. Tell it to run long commands such as test batches in the foreground, split into pieces that finish within its Bash timeout, or to poll their output: background completion notifications often never reach a subagent, which then sits idle after its commands have finished. If you cannot start a subagent, use Codex's `check` role on its default model. Use a new thread: a model judging its own work misses more of its failures. Resuming the author's thread suits only rerunning checks whose expected results are already fixed.
3. Weigh each counterexample before acting on it. A concrete input, an `expected_source` outside the code under test and an obvious fix are enough: just fix it. Check it yourself first when something looks off: the expected value is inferred rather than sourced, the input is not reachable from the real entry point, it contradicts what you know about the code, or the fix would change a contract or design. If it does not hold, take your evidence back to the verifier (for Codex, the `codex` skill's "Treating results").
4. A clean result is only as strong as its `coverage`. If `not_covered` includes the risky part of the change, extend the verification or tell the user.
5. When a fix goes back to an implementer, hand over each counterexample with its root cause, not a patch list. Let the fix cover the class of problem and its sibling instances, and prefer removing or narrowing a mechanism over adding one: a new mechanism is new surface for the next round, and fix-introduced counterexamples are the usual way these loops grow. Record unrelated or pre-existing issues found along the way instead of fixing them in the loop, since each addition widens what the next round has to verify.

   Which implementer: resume the author's thread for a first, local fix; it already knows the code. Once a fix has introduced new counterexamples, or two rounds have not converged, the approach is the problem and that thread's history anchors the next attempt on it: start a new implementer thread with the root cause, what was tried and why it failed.
6. After fixing, continue the same verifier to re-verify: the Codex thread by id, or the same subagent. A re-verification round reruns the earlier counterexamples with their original inputs and checks the fix diff and what it touches. Do not ask it to audit the unchanged parts again: a fresh full audit always turns up something new, and rounds stop converging.
7. If counterexamples are still open after two rounds, triage each one before deciding on another round:
   - **In the core of the original contract, and the count is shrinking**: the loop is converging; another round is worth it.
   - **Introduced by an earlier round's fix**: the fix approach is wrong. The next fix, on a new implementer thread (step 5), removes or narrows that mechanism.
   - **In a corner of the contract that no current caller reaches** (another feature combination, an API path nobody uses yet): this is a contract decision, not a verification problem, and it belongs to the user. The options are to narrow the contract and fail loudly on the unsupported case, to keep supporting it, or to record an issue. Narrowing converges fastest; more rounds on an unbounded contract do not.

   Tell the user the triage and your recommendation. Continuing a converging loop or changing the fix approach is your call; narrowing or widening the contract is theirs.

## Pre-commit review

1. Run it when the user asks, or before committing or merging a batch of non-trivial changes. Use the `codex` skill's Review section: the default for uncommitted changes, `--base <branch>` for a branch. Put known risk areas in the focus file.
2. Review is read-only and runs no code. To find counterexamples by actually exercising the change, use independent verification instead.
3. Go through each finding: fix the ones that clearly hold, check doubtful ones against the code before deciding, and tell the user which you dismissed and why.
4. Review the change once. After fixing, check only the fixes (name them in the focus file, or read the fix diff yourself) instead of reviewing the whole change again: each fresh review of the whole change finds new things, so repeated full reviews do not end. Non-blocking findings (style, maintainability) go to the user as a list, not into another round.
