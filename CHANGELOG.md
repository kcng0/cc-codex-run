# Changelog

## 0.1.15 — 2026-12-22

- New `codex-image` skill for generating and editing images with Codex's built-in image generation. Claude writes a brief of what the picture must show (purpose, format, scene, subject, framing, style, light, references) with three to five checks that can be seen in the result, and leaves prompt structure to Codex's own `$imagegen` skill. Claude then opens the file itself, compares the final prompt with the brief to tell a prompt miss from a rendering miss, and fixes one thing at a time on the same thread. The `codex` skill points to it.
- `--install-skills` installs every skill the package ships. The list was hard-coded in the CLI, so a new skill would have been left out; the build now records it from `plugin/skills/`.

## 0.1.14 — 2026-12-14

- Tightened `codex-delegate` into a more concise, general, positively framed policy: defines blockers by real impact at the authoritative boundary, keeps non-blocking findings out of fix loops, and closes review fixes directly via the fix diff (reserving a second targeted review for structural rewrites).

## 0.1.13 — 2026-12-14

- Corrected: a role's `developer_instructions` cannot let Codex spawn subagents. Codex appends a notice after them that cancels earlier permission to delegate and allows subagents only when the task, AGENTS.md or a skill explicitly asks; 0.1.10 said the role decides. A role can still forbid them. The `codex` skill says so, and the `codex-delegate` skill has Claude allow read-only subagents in the task file when a slice needs wide reading or search, with the edits kept in the implementer's thread.
- `codex-run` prints `ok` reports inline under `--- report ---` (up to 4,000 chars; longer reports are truncated with the path to `report.md`), so callers no longer have to shell out to read `report=` after every run.
- Dropped the rigid `complete / partial / blocked` first-line convention from the `codex` skill and bundled `implement` role in favor of leading with the outcome and decisions/open issues. Updated `codex-delegate` to keep small fixes/follow-ups short, keep slow full-repo gates out of every Codex turn, avoid duplicate `/tmp` report files, and cap review–fix loops at two rounds.

## 0.1.12 — 2026-12-05

- Independent verification is removed. The `check` role and `schemas/check.json` are no longer bundled, and the `codex-delegate` skill covers implementation and pre-commit review only. An adversarial verifier always found another counterexample, and each one opened a fix round, so verification loops drifted from what the user asked for and did not converge. Its useful part, expected results that the author did not choose, moves into the implementation task: Claude writes three to five acceptance scenarios from the contract (more for high-risk changes), the `implement` role runs each through its real entry point and reports whether it holds, and Claude triggers the real entry point once itself. Code defects are left to one read-only review, whose rubric reports only defects the change introduced. Users who relied on `--role check` can keep their own copy in `$CODEX_HOME/agents/`.
- Delegated work stays inside what the user asked for. Every task file carries the contract: the user's goal, non-goals and decisions, in their words, plus a path to the spec. A design, fix or finding that reaches past it goes to the user as a decision instead of being built. The `critic` review checks a design against it, and the `implement` role fixes sibling instances only within it.
- Task files carry what is particular to the task and point to the rest: the spec by path, and how to run the project through its `AGENTS.md`/`CLAUDE.md` instead of restating servers, databases and test commands. The interface contract is written out only when no spec fixes it yet, and file ownership only for parallel slices.
- Implementation goes out one PR-sized slice per task, each on a new thread, instead of whole phases: a thread that ran for hours reread a context of several hundred thousand tokens on every call and lost quality as it compacted.
- Pre-commit review runs once with the contract in the focus file, so decided changes are not reported as defects; afterwards only the fixes are checked, and a fix that introduces new findings moves to a new implementer thread with a different approach.
- Fixed: `--review` ran with the sandbox from Codex's config (for example `danger-full-access`) even though it is documented as read-only, since it takes no `-s` or role. Its thread now starts read-only, so the review subagent reads the code and runs only read-only commands. Model and effort still come from Codex's config unless `-m`/`-e` override them.

## 0.1.11 — 2026-12-04

- Fix rounds no longer stay on the original implementer by default. The `codex-delegate` skill resumes the author's thread only for a first, local fix; once a fix introduces new counterexamples or two rounds have not converged, it starts a new implementer thread with the root cause, what was tried and why it failed, since the old thread's history anchors the next attempt on the failed approach. Independent verification of Codex's work uses a new thread when it falls back to Codex; resuming the author's thread is left for rerunning checks with fixed expected results. The `codex` skill's resume criteria match.

## 0.1.10 — 2026-12-03

- Removed `--allow-subagents`. Whether Codex spawns its own subagents now follows the role's `developer_instructions` and the user's AGENTS.md; codex-run adds nothing about them. The `agents.enabled=false` config it used to send by default had stopped having any effect (Codex now uses the `multi_agent_v2` feature), so runs without the flag were not actually kept from spawning subagents. A role that should stay in one thread says so in its instructions. Passing `--allow-subagents` is now a usage error.
- Stopping a run also stops its subagents. Interrupting the root turn left the subagents it had spawned running on the daemon, so a stopped design task kept two `astra max` subagents working. On SIGTERM, on `-t`/`--idle` limits and with `--stop <thread>`, codex-run now also interrupts the turns in progress on the subagent threads under it.
- `--resume` on a thread that is still working steers the follow-up into the turn in progress (`turn/steer`) instead of waiting for it to end, and returns at once with `status=steered`; the run already following the turn reports the combined result (with no other client following, this run follows it to the end). The `codex` skill tells Claude to send corrections, decisions and added cases for a running task this way as soon as they come up, instead of waiting for the run to finish and starting another turn.

## 0.1.9 — 2026-12-03

- The `codex-delegate` skill has the `critic` role review a design once before implementation is dispatched, when the design sets a contract other modules build on (a kernel or shared-library API, a cross-module data shape, a configuration surface): is the contract bounded, does the upstream library already do it, does each setting sit at the right level. Design flaws were otherwise found after implementation, one fix round per module.
- A fresh Claude subagent verifying Codex's work is told to run long commands in the foreground in pieces within its Bash timeout, or to poll their output, since background completion notifications often never reach a subagent and it sat idle after its test batches had finished.
- Implementation reports and the bundled `implement` and `check` roles lead with the outcome and anything that needs a decision, and put long logs and per-item detail in files the report points to, so multi-day orchestration does not fill Claude's context with whole reports.

## 0.1.8 — 2026-12-03

- Verification and review loops converge instead of running round after round. The `codex-delegate` skill has a re-verification round rerun the earlier counterexamples and check the fix diff, not re-audit the whole change, and a pre-commit review is done once, with only the fixes checked afterwards. Verification tasks carry the design and the decisions already made with the user (accepted trade-offs, non-goals), and leave code-quality review to a single pass at the end instead of making it part of pass/fail. Fixes go back with root causes rather than patch lists, prefer removing or narrowing a mechanism over adding one, and leave unrelated issues for later. After two rounds Claude triages each open counterexample instead of only handing them over: converging core issues get another round, fix-introduced ones change the fix approach, and ones in contract corners no current caller reaches go to the user as a contract decision (narrow and fail loudly, keep supporting, or record an issue). The bundled `check` role follows the same re-verification scope and says whether a fix introduced each new counterexample and whether any caller reaches it; the `implement` role fixes root causes and sibling instances and reports unrelated issues instead of fixing them.

## 0.1.7 — 2026-11-22

- Subagents no longer sit idle after a background run has ended. Claude Code often does not deliver a background command's completion notification to a subagent, and the `codex` skill told every caller to end its turn and wait for it. A run now writes `codex-run: job=<dir>` to stderr when it starts, and the new `codex-run --wait <job> [-t SECONDS]` blocks in the foreground until the run ends and prints its result, or prints `status=running` after `-t` (default 540 s, inside the Bash timeout); a client that died without a result gives `status=orphaned`. `--wait` only reads the job directory and never interrupts the turn. The skill keeps the notification for the main session and has subagents poll with `--wait`, and explains why a foreground dispatch with a Bash timeout is not a substitute (the timeout's SIGTERM interrupts the turn). Each job now also holds `result.json`.

## 0.1.6 — 2026-11-17

- A model that stays at capacity after Codex's own retries now ends the run with `status=capacity` instead of being retried on the same thread for up to the wall-clock limit (the old backoff could hold a run for hours, visible only by polling). The error names the model and the kept thread, and the `codex` skill has Claude check for partial edits and retry the original task on a new thread with the same model.
- The `codex-delegate` skill now loads before any implementation, verification or review is handed to Codex, including when the user already asked for it, not only when deciding whether to delegate. Previously "have Codex implement X" loaded only the `codex` skill, and implementation tasks often lacked the real entry point. The `codex` skill also points to `codex-delegate` for these tasks, and its description covers Codex's built-in tools such as image generation.
- The `codex` skill's guidance follows how it was actually misused: runs are bare background Bash calls (no `&`, `nohup` or redirection) so the completion notification arrives, and Claude waits for it instead of polling; a thread holds one task rather than serving as a standing worker; a task that writes files starts from a restorable state; and `--attach` on a turn that already ended points to `report.md` or `--resume`. Verification tasks state what the verifier may use to trigger the real entry point.
- The bundled roles carry a `name` field, so they also work as Codex agent roles when copied to `$CODEX_HOME/agents/`.
- The `codex-delegate` skill picks the independent verifier by who wrote the change, so verifier and author come from different providers: Codex's `check` role (default model) verifies Claude's changes, and a fresh Claude subagent given the `check` role's instructions and schema verifies Codex's. It no longer switches to another Codex model with `-m`, since a same-provider model adds little independence. The task file now describes the change by its contract and expected behavior and leaves out the author's report and verdicts. When falling back to Codex for a Codex-written change, Claude decides between a new thread and resuming the author's thread by how much independent judgement the change needs.

## 0.1.5 — 2026-11-05

- Long tasks are no longer cut at 90 minutes while they are still working. The new `--idle` (default 1800 s) interrupts a turn that has produced no event of its own or its subagents' for that long, with `status=stalled(Ns)`. The wall-clock limit `-t` now defaults to 14400 s (was 5400 s) as a bound on tasks that stay busy without converging. Both statuses print an error naming the cause and the `--resume` thread, and `meta.json` records both limits.

## 0.1.4 — 2026-11-05

- The `codex-delegate` skill has Claude weigh verification counterexamples and review findings instead of accepting them outright: clear, well-sourced ones are fixed directly; doubtful ones (inferred expected value, input unreachable from the real entry point, conflicts with the code, or a fix that changes a contract) are checked first and disputed with evidence. A clean verification is judged against its `coverage` / `not_covered`, re-verification stops after two rounds with open counterexamples handed to the user, and dismissed review findings are reported to the user.

## 0.1.3 — 2026-11-05

- `--answer` no longer sends a second reply when the question was already answered (in the Codex app, by another client, or by an earlier `--answer`). It sends nothing, prints `not_sent=` and `prior_reply=` (the reply found on the thread), and follows the turn like `--attach`, or reports the turn that already finished.
- An async question stays recognized as unanswered when Codex keeps posting messages after asking it. Previously `--answer` waited for a blocking question first and `--attach` followed instead of returning `status=question`.
- README, GitHub and package descriptions now lead with what the tool is for: Claude answers Codex's questions and keeps the run moving.

## 0.1.2 — 2026-11-04

- The `codex` skill calls its script as `node <path>`, so it works when an installer drops the executable bit (cc-switch installs from GitHub did, giving "Permission denied").

## 0.1.1 — 2026-11-04

- Published to npm as `cc-codex-run`. No code changes.

## 0.1.0 — 2026-11-04

First public version, extracted from a private Claude Code skill.

- Runs Codex turns on the local app-server daemon; threads stay visible and resumable in the Codex app.
- Question round-trips (`status=question` / `--answer`), including questions asked by Codex subagents.
- `--attach`, `--stop`, `--ps`, `--review`, `--schema` (validated locally with Ajv), `--json`, `--install-skills`.
- Sandbox precedence: `-s`, then the role's `sandbox_mode`, then Codex's own config. No sandbox is forced by default. Each thread's sandbox is recorded; `--resume` reapplies it only when the daemon reports a wider one (a reloaded thread falls back to the config default), and never widens a narrower one. `--answer`/`--attach` reject `-s`: the waiting turn keeps its sandbox.
- Refuses app-servers older than 0.164.0.
- Fixes over the private version:
  - events from another turn on the same thread no longer end the run
  - a stop signal while `turn/start` is in flight now interrupts the new turn
  - `--attach` reads back a final answer produced before it attached
  - `--ps` lists every loaded thread instead of the first 100
  - an explicit `workspace-write` turn keeps `network_access`, `writable_roots` and the `/tmp` settings from `[sandbox_workspace_write]` instead of resetting them to the defaults
  - an overdue `turn/completed` is resolved by reading the turn status back from the daemon; a turn still active is never reported as done
