---
name: codex
description: Run tasks on OpenAI Codex through the local Codex app-server daemon — pick a role or model, run several in the background, answer Codex's questions, resume a thread by id, or run Codex's built-in review. Use whenever you need to call Codex, including when the user wants Codex's own built-in tools.
allowed-tools: Bash(node ${CLAUDE_SKILL_DIR}/scripts/codex-run.mjs *)
---

# Calling Codex

Script: `node ${CLAUDE_SKILL_DIR}/scripts/codex-run.mjs` (always call it with `node` and this full path, since some installers drop the executable bit; `-h` lists options). Tasks run on the local Codex app-server daemon (started automatically). Thread names start with `[codex-run·<role>]`, and the user can watch or take over them in the Codex app.

## Dispatching

1. Write the task to a file. Codex cannot see this conversation, so the task must stand alone: goal, working directory, file ownership, known facts, constraints, a checkable definition of done, and what to do when information is missing (assume and report it, or stop and report blocked). Put one task in each run, and dispatch unrelated work separately.
   - For implementation or pre-commit review, load the `codex-delegate` skill before writing the task: it sets what each of those tasks must also contain.
   - For generating or editing images, load the `codex-image` skill first, for the same reason.
   - Before a task that writes files, make sure the current state can be restored (commit, stash or a separate worktree): an interrupted run leaves its partial edits behind.
2. Run it as a background Bash call (`run_in_background: true`) with the bare command below, without `&`, `nohup` or output redirection, so the harness notifies you when it ends. Its output starts with a `codex-run: job=<dir>` line (step 3 uses it):

   ```bash
   node ${CLAUDE_SKILL_DIR}/scripts/codex-run.mjs --role <role> -C <workdir> <task file>
   ```

   - **Roles** set the responsibilities and the default model, effort and sandbox. `--roles` lists them; roles in `$CODEX_HOME/agents/` shadow the bundled examples. If the task is clearly lighter or harder than the role's default, override with `-m`/`-e` (pick from `--models`). If results are weak, first tighten the task (definition of done, verification), then start a new thread with higher effort.
   - **Without a fitting role**, pass only `-m`/`-e`. The task file then has to state the definition of done and what to report (outcome, decisions/open issues, and verification results).
   - **Limits**: `--idle` (default 1800 s) interrupts a turn with no event from it or its subagents for that long (`status=stalled(Ns)`). `-t` (default 14400 s) caps the run's wall-clock time (`status=timeout(Ns)`). A complex task that keeps working is not cut by `--idle`, so do not raise `-t` in advance. Lower `-t` when the user wants a tighter time or cost bound. Raise `--idle` only when the task runs a single command that stays silent for longer.
   - **Sandbox**: `-s` wins, then the role's `sandbox_mode`. Without either, a new thread gets Codex's own config default, and `--resume` keeps the thread's current sandbox. If the daemon reports a wider sandbox than codex-run recorded for that thread (a thread reloaded from disk falls back to the config default), the recorded one is reapplied; a narrower one is never widened. `--answer`/`--attach` do not take `-s`, because the waiting turn keeps its sandbox. Approvals are always off (`approvalPolicy=never`), so a command that needs to leave a restricted sandbox fails with "Approval requests were disabled". Choose a sandbox wide enough for the task rather than expecting escalation. Under `read-only`, shell commands cannot write anywhere, not even `/tmp`. Under `workspace-write`, only the `-C` dir and `/tmp` are writable, `.git` is read-only (no commits), and the network, localhost included, is off unless the user enabled `network_access`. Pass `-s danger-full-access` when the task must install dependencies, start a local server, use caches in the home directory, or commit. Codex's built-in web search works in every sandbox. Outside `danger-full-access`, MCP tool calls fail with "MCP tool call requires approval" (Codex has no global switch for this), and skills that run scripts get the shell limits. A task that needs MCP tools, such skills or the network gets `-s danger-full-access` (or a role that has it); state any read-only requirement in the task file instead.
   - **Subagents**: codex-run adds nothing about them. Codex appends a notice after the role's instructions that cancels earlier permission to delegate and allows subagents only when the user (the task file), AGENTS.md or a skill explicitly asks. So a role can keep Codex from spawning subagents but cannot let it; to allow them, say so in the task file (for example, which kind of subagent for what) or rely on the user's AGENTS.md. `--ps` shows any subagent a thread starts. If `turn/completed` is overdue (a final answer exists, all subagents ended, 5 s of quiet), the script reads the turn's status back from the daemon. A finished turn or an idle thread ends the run with an `inferred=` line; a turn still active keeps being followed.
   - **Structured results**: `--schema <JSON Schema file>` sets the turn's `outputSchema` and validates the final message locally. A message that is not JSON or does not match gives `status=failed`. The schema is bound to the turn: after a question, answering with `--answer` keeps the same turn and the same schema, so do not re-run with `--resume` just to get structured output.
   - `--json` prints one JSON object instead of `key=value` lines (also with `--wait`).
3. **Wait for the run to end.** How depends on whether you can count on the harness waking you:
   - **Main session**: wait for the completion notification. Until it arrives, work on something else or end your turn; polling (`--ps`, `sleep` loops, reading the output early) only spends turns. If something for the same task comes up meanwhile (a correction, a fact you just learned, a decision from the user, an added case within the same scope), send it now with `--resume` (see Resuming) instead of waiting for the run to end and starting another turn.
   - **Subagent** (you were started by the Agent tool), or any caller that already missed a notification once: completion notifications often never reach a subagent, so ending your turn or waiting on Monitor can leave you idle long after the run ended. Instead, read the `job=` line from the background output and, in the foreground, repeat `node ${CLAUDE_SKILL_DIR}/scripts/codex-run.mjs --wait <job>` until it prints a status other than `running`. Each call blocks up to 540 s (`-t` changes it, keep it under the Bash timeout) and then prints the run's normal result. It only reads the job directory, so stopping it never affects the turn. `status=orphaned` means the client died without a result: read its background output for the error and `--attach` if `--ps` still shows the turn.
   - Do not run the dispatch itself in the foreground with a Bash timeout to get the same effect: when Bash kills the client on timeout, the SIGTERM interrupts the turn on the daemon.

   Once it has ended, read `status`, `session`, `model`, `sandbox` and `report` (short reports are printed inline under `--- report ---`; if truncated, read the file at `report=`). The run has ended only when the result block above is printed.
   - `model` and `sandbox` are what the run actually used. If they differ from what you expected, find out why before trusting the result.
   - `commands=` points to the commands Codex reported (exit code, cwd, including subagents). Commands Codex runs through its code-mode `exec` tool are not reported there.
   - `--- changed files ---` lists files written through apply_patch only. Treat `git status` / diff as the real scope of changes.
   - Use these to check the report's claims about checks run and file ownership.
   - **Open issues or unfinished work** in the report: if information is missing, provide it and resume; if it is a design decision, decide it yourself and resume; if it is outside the delegated scope, take it over or ask the user.
4. **`status=question`**: Codex asked something (an async question, or a blocking `request_user_input`). The turn is still waiting on the daemon; the client exited and printed the questions with their options. Options marked "free-form answer allowed" may be answered outside the list.
   - **You answer it, not the user**: decide whatever the task, docs, code or earlier decisions settle. Questions that belong to the user (product trade-offs, scope, irreversible effects) go to the user first. If the question points out a conflict between the task file and the docs, check which one is right and fix the task file.
   - **Sending the answer**: write the answer to a file and run the printed `--- answer ---` command in the background: `codex-run --answer <question thread> --role <same role> -C <same dir> [--schema <same schema>] <answer file>`.
     - If a subagent asked, the question thread is the subagent's (`question_thread=`); the run still follows the root turn and reports on `session`.
     - Write the answer itself (an option's label for a choice).
     - When several questions with ids are listed, write JSON `{"<question id>": "answer"}`. A malformed answer gives `status=failed` while Codex keeps waiting; fix the file and `--answer` again.
   - **Answered elsewhere**: the question can also be answered in the Codex app (or by another client). If nothing is waiting when `--answer` runs, the answer file is not sent, a `not_sent=` line is printed (plus `prior_reply=` with the reply found on the thread, when there is one), and the run follows the turn like `--attach`, or reports the finished turn. Any user message after the question counts as its reply, including an unrelated one the user sent in the app, so check `prior_reply` against the question. If it does not answer it or conflicts with your answer, Codex either asks again (another `status=question`) or decides on its own: check the report against your answer and send a correction with `--resume`.
5. **Any other non-`ok` status**: diagnose from the printed error and `<job>/stderr.log` before re-dispatching; do not retry blindly. `disconnected` means the daemon connection dropped (for example a daemon update). The thread is kept, so continue it with `--resume`.
   - `stalled(Ns)`: the error names the last event and when it arrived. Check `--ps` and the tail of `<job>/events.jsonl` to tell a stuck daemon or model from a task waiting on a silent command, then `--resume` with what to do next.
   - `timeout(Ns)`: the run kept going until the wall-clock limit. Read the commands and the last messages in `<job>/events.jsonl` to see whether it was converging. If it was, `--resume` it. If it was looping, tighten the task (narrower scope, a clear stopping point) before resuming or starting over.
6. **`status=capacity`**: the model stayed at capacity after Codex's own retries inside the turn, and the run stopped. The thread is kept and may hold partial edits: check `git status`, decide whether to keep or restore them, then start a new thread on the same model (`-m <model>`, as the error prints) with the original task, noting any partial edits you kept. If the new thread hits capacity too, wait a few minutes before the next attempt, or ask the user.
7. **Job directories** are under `$CODEX_RUN_HOME/jobs` (default `~/.local/state/codex-run/jobs`). Finished jobs older than 7 days are pruned automatically. You may delete a job directory once you are done with it; leave other jobs alone, since they may belong to other sessions.

## Watching and stopping

- `--ps` lists threads with a turn in progress on the daemon (model, directory, parent for subagents). Use it as the truth for how many tasks are running.
- **Stop**: TaskStop on the background Bash is enough. On SIGTERM the script interrupts the turn on the daemon, including a turn whose start request was still in flight, and the turns of the subagents it spawned (they would otherwise keep running), and prints `status=interrupted`. If the client is already gone (killed, or left over from another session), use `--stop <thread>`, which also stops the active subagent threads under it. Ending only the client does not stop the turn.
- **Re-attach**: if the client exited while the turn is still running, run `--attach <thread> -C <same dir>` in the background. It sends no input and does not interrupt, and if the final answer was produced before you attached, it is read back. If it reports no turn in progress, the turn already ended: read `<job>/report.md` if the job got that far, else `--resume` the thread asking for its final report. To replace a running client, `kill -KILL <old client pid>` first (SIGKILL skips the interrupt handler, so the turn is unaffected); do not use TaskStop for this.

## Parallel runs

- Several background calls in one message run in parallel. Their file ownership must not overlap. When changes would cross, give each task its own git worktree as `-C` and merge them yourself.
- Tell each task that other collaborators exist and must not have their changes reverted, and assign shared resources (ports, databases, whether dependencies may be installed).

## Resuming

A thread holds one task, not a standing worker for a module or role: by default every task gets a new thread. Resume only when the next turn depends on **the same task's** context in that thread: filling in what an incomplete or blocked report lacked, a first fix of what its own work got wrong, discussing a disagreement about its result, or continuing after `disconnected`.

Start a new thread, and hand over the needed conclusions in the task file, when:
- it is a new task or goal (even with the same directory and role)
- the direction changed
- you need a different model or effort
- the thread's approach failed (a fix introduced new problems, or two rounds did not converge), so its history would anchor the next attempt
- you need a judgment independent of earlier conclusions

When unsure, start a new thread.

```bash
node ${CLAUDE_SKILL_DIR}/scripts/codex-run.mjs --resume <thread> --role <same role> -C <same dir> <follow-up file>
```

Resume by thread id (parallel runs make "last thread" ambiguous). The follow-up file holds only the new instructions.

**While the turn is still running**, `--resume` steers the follow-up into it instead of waiting: Codex reads it at its next step and folds it into the same work, and the run already following the turn reports the combined result, so this call returns at once with `status=steered` and that run's job (if no client was following, it follows the turn itself). Steer when the input changes what the running turn should do (a correction, a decision, a newly learned fact, an added case within the same scope); the earlier the better, since work done before Codex reads it may be redone. A different task still gets its own thread. Steering cannot change the sandbox, model or schema of the running turn.

A resumed thread keeps its model and effort and does not accept `-m`/`-e`. `--role` contributes its instructions and sandbox, never its default model. To switch models, start a new thread and hand over the earlier conclusions and open questions.

## Review

```bash
node ${CLAUDE_SKILL_DIR}/scripts/codex-run.mjs --review [--base <branch> | --commit <sha>] -C <repo> [focus file]
```

Runs Codex's built-in review of git changes in a read-only sandbox; uncommitted changes (including untracked files) by default. Model and effort come from Codex's config unless `-m`/`-e` override them. The optional focus file names the risks to look at. `--review` takes no `--role`, `--resume`, `-s` or `--schema`.

## Treating results

Codex is a colleague, not an authority. Treat the report as leads. Read the diff and confirm the behavior on the real entry point before delivering. Settle disagreements by resuming the thread: say you are Claude, which model you are, and give evidence. If you still disagree, hand it to the user.
