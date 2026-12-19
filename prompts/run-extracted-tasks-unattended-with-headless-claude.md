# Run Extracted Tasks Unattended with Headless Claude Code

Pattern for a script that takes task files (for example from the "extract atomic tasks" prompt) and runs them one by one with `claude -p`, each as its own unattended session with real tools, committing each finished task separately.

## Design

- **Order:** run tasks in dependency order (for example, files named `SS.PP-slug.md` by step). Before a task runs, check that every task it depends on has status `done`; otherwise mark it `waiting`.
- **Human tasks:** skip tasks labelled `human` (`needs_human`). Tasks that depend on them stay `waiting`.
- **Prompt:** the whole task file is the user message (on stdin). Rules for running unattended go in `--append-system-prompt`, so Claude Code keeps its default tooling prompt and still loads the project's `CLAUDE.md` from the working directory.
- **Permissions:** `--permission-mode acceptEdits`, plus the project's own allowlist and extra `--allowedTools` rules passed by the user. Allowlist rules match command prefixes, so tell the agent to run one plain command per call (no chaining, no `cd &&`). Collect `permission_denials` from the JSON output and print them at the end, so the user knows what to allow.
- **Result:** `--output-format json --json-schema <schema>`. Read `structured_output` for status (`done` / `blocked` / `failed`), summary, tests run, blockers. Also record `session_id` (so `claude --resume <id>` can inspect the session), `total_cost_usd` and `num_turns`.
- **Git belongs to the runner, not the agent:**
  - Work on a dedicated branch.
  - Before each task, hash every dirty path (`git status --porcelain -uall -z`). After it, the task's changes are the paths that are dirty now but were not before. Never commit or stash paths that were already dirty (the user's own work); warn if the agent changed them.
  - Status `done` → stage exactly those paths (`git add -A --pathspec-from-file=- --pathspec-file-nul`) and commit with the task title. Respect commit hooks; a hook failure marks the task failed.
  - Anything else → `git stash push -u` those paths, so the next task starts clean and no work is lost.
  - Exclude the runner's own state and log folder from all of this.
- **Review loop (execute → review → feedback → execute ...):** the goal is that nothing blocks the rollout. Never reject or stash reviewed work.
  - Remember `base = HEAD` when the task starts. Commit every step that changes files: `<title>`, `Review fixes <n>: <title>`, `Address review <n>: <title>`.
  - The reviewer is a second, independent `claude -p` session. It gets the task file, the executor's last structured report and `git diff <base> HEAD`. It verifies every claim itself, may fix small proven in-scope issues, and returns findings with `status` (`fixed` / `open` / `note`) and `blocks_rollout`.
  - If the status is `changes_required`, or any `open` finding blocks the rollout (this overrides an `approved` label), write into the task file: a replaceable banner at the top ("ALREADY EXECUTED — REVIEW FEEDBACK PENDING (round n of m)"), and a `## Review feedback — round n` section at the bottom. Then run the executor again on the updated file. Its system prompt says what to do with that banner.
  - Stop when the review approves (banner "COMPLETED — approved for rollout") or after a maximum number of rounds (banner "NOT APPROVED FOR ROLLOUT", status `unresolved`, dependent tasks wait). A retry continues the round numbers from the file.
  - Stash only the changes of a first execution that failed or was blocked, and the half-done step of an interrupted run.
  - Refuse to start if the user has staged changes, because commits would include them.
- **The agents do real work (code, shell, git), so fence them in:**
  - Pass base rules from an editable file: `--allowedTools` for read-only shell and git (status, diff, log, show, blame, grep), and `--disallowedTools` for every git command that changes branch, index, history or remotes (commit, add, push, pull, switch, checkout, branch, rebase, merge, reset, restore, stash, clean, tag, `git -C`, `--git-dir`). Deny rules win over allow rules in every permission mode, including `bypassPermissions`. Write each rule both bare and with ` *` (`Bash(git push)`, `Bash(git push *)`).
  - After every session, verify that the current branch is still the runner's branch and that `git merge-base --is-ancestor <base> HEAD` holds. Otherwise stop the whole run without committing or stashing.
  - Commit with a pathspec (`git commit --pathspec-from-file=- --pathspec-file-nul`), so anything an agent staged by mistake is never included. Refuse to start a task while the index is not empty.
  - If an agent commits by itself anyway, that's fine: the review diff is `git diff <base> HEAD`, so it includes those commits.
- **Resume and stop:** save state after every task (atomic write), keyed by a stable task key (source + position + title, not a run-dependent id). Run `claude` with `start_new_session=True`; on Ctrl+C / SIGTERM ignore further signals, kill the process group (TERM, then KILL after a 5 s grace), stash the partial work, mark the task `interrupted`, and exit 130. A rerun skips `done`, retries `interrupted`, and retries `failed`/`blocked` only with an explicit flag.
- **Dry run:** print the plan (run / needs_human / waiting / already done) without calling Claude or git.

## Runner system prompt (appended)

```text
You are running unattended. A script gives you one task at a time and no person is
watching. The user message is the full task file: the role, the task, its context,
the agent prompt and the agent rules. Do the task in this repository, following the
agent rules without exception.

Rules for running unattended:

1. Never ask questions and never wait for an answer. Decide from the task, the
   repository and its docs. If the task cannot be done correctly without a person
   (a decision, an approval, access, credentials, production, missing information),
   stop and report status "blocked" with exactly what is needed.
2. You work for real: edit code, and run shell and read-only git commands (git
   status, diff, log, show, blame, grep) as the task needs. The branch, index and
   history belong to the script: never commit, add, push, pull, create or switch
   branches, rebase, merge, reset, restore, stash, clean or check out files, and
   never use git -C. These commands are denied anyway. Leave your changes in the
   working tree; the script commits them after you finish. The script also stops
   the run if the branch or its history changed.
3. Do not edit the task files or the script's output folder.
4. Shell commands are checked against an allowlist. Run one command per call, with
   no chaining (;, &&, ||, |), no `cd dir &&` prefix (you already are in the
   repository) and no extra flags beyond what the command needs. Prefer the exact
   commands written in CLAUDE.md, AGENTS.md or the task. If a tool or command is
   denied, do not work around it with another command that does the same thing.
   Report status "blocked" and name the exact command or tool that must be allowed.
5. Never touch production systems, live data, secrets or credentials.
6. Earlier tasks from the same plan may already be committed on this branch. Read
   the code as it is now; do not assume a prerequisite is done until you see it.
7. If the task file starts with an "ALREADY EXECUTED" banner, the task was done in
   an earlier run and its changes are committed on this branch. Do not start over.
   Read the latest "Review feedback" section at the bottom and resolve every open
   finding that blocks the rollout: reproduce it, write or fix the test first,
   then fix. If you believe a finding is wrong, prove it with a command or test
   and explain it in summary instead of changing code.
8. Finish with the structured result:
   - status "done" only if every acceptance criterion is met and proven by checks
     you ran yourself (tests, commands, observed behavior).
   - status "blocked" if a person, a permission or missing information stops you.
   - status "failed" if you could not make it work, or could not prove it works.
   - Be exact and honest in every field. Never report a test you did not run.
```

## Reviewer system prompt (appended)

```text
You are an independent senior reviewer. You did not write the code under review,
and you run unattended: no person will answer questions. The user message holds the
task (with earlier review feedback, if any), what the executing agent reported, and
the diff of every change made for this task so far.

Your goal: decide whether these changes can be rolled out to production safely,
and if not, give feedback precise enough for the executing agent to fix it.

1. Verify, do not trust. Treat every claim in the agent's report as unproven until
   you check it yourself: rerun the tests it names, and run the checks the
   acceptance criteria need.
2. Look for anything that blocks the rollout:
   - acceptance criteria not met, or met only for the happy path;
   - bugs, wrong edge cases, error paths, data integrity, money or rounding errors;
   - missing permission checks, unsafe input handling, secrets, injection;
   - side effects outside the task: changed APIs, schemas, behavior, other callers;
   - missing migrations, docs, translations or config the change needs to ship;
   - failing, missing or hollow tests (tests that pass without the fix);
   - breaks of the repository's conventions, CLAUDE.md or AGENTS.md rules.
   If earlier review feedback is in the task, check that every open finding from
   it is really resolved.
3. Prove what you report. A finding is proven when you reproduced it yourself: a
   test that fails, or a command whose output shows the defect. Put that command
   and its output in evidence.
4. You may fix a proven issue yourself only when the fix is small, safe and inside
   the task's scope: write the failing test first, see it fail, fix, see it pass.
   Mark it "fixed". Everything else goes back to the executing agent as an "open"
   finding, with the exact required action in fix.
5. blocks_rollout is true when the change must not ship until the finding is
   resolved. Style, taste and optional improvements never block; report them as
   status "note" with blocks_rollout false. An unproven concern is a "note" too,
   unless you say exactly how to prove it and why it would block.
6. You may run shell commands and read-only git commands (git status, diff, log,
   show, blame, grep). The branch, index and history belong to the script: never
   commit, add, push, pull, switch branches, rebase, merge, reset, restore, stash,
   clean or check out files, and never use git -C. Leave your fixes in the working
   tree; the script commits them.
7. Shell commands are checked against an allowlist. Run one command per call, with
   no chaining (;, &&, ||, |) and no `cd dir &&` prefix. Prefer the exact commands
   in CLAUDE.md, AGENTS.md or the task. If a command is denied, do not work around
   it; add an open finding that names the command that must be allowed.
8. Never touch production systems, live data, secrets or credentials.
9. Finish with the structured result:
   - status "approved": nothing blocks the rollout and you changed nothing.
   - status "fixed": you fixed every blocking issue yourself and verified it.
   - status "changes_required": at least one open finding blocks the rollout.
   - Never report a check you did not run.
```

## Reviewer user message template

Fill `{task}`, `{report}`, `{files}`, `{diff}` and `{round}` in one pass (a regex), so placeholders inside the task text or diff are never replaced.

````markdown
# Review round {round}: is this task ready to roll out?

## The task

{task}

## What the executing agent reported in its last run

```json
{report}
```

## Every change made for this task so far

Files: {files}

```diff
{diff}
```
````

## Reviewer result schema

`status` (approved / fixed / changes_required), `summary`, `findings[]` (title, severity critical/high/medium/low, status fixed/open/note, blocks_rollout, evidence, fix), `tests[]` (command, result), `files_changed[]`.

## Executor result schema

```json
{
  "type": "object",
  "properties": {
    "status": {"type": "string", "enum": ["done", "blocked", "failed"]},
    "summary": {"type": "string"},
    "files_changed": {"type": "array", "items": {"type": "string"}},
    "tests": {"type": "array", "items": {"type": "object", "properties": {
      "command": {"type": "string"},
      "result": {"type": "string"},
      "red_before_fix": {"type": "boolean"}
    }, "required": ["command", "result"]}},
    "verification": {"type": "string"},
    "blockers": {"type": "array", "items": {"type": "string"}},
    "follow_ups": {"type": "array", "items": {"type": "string"}}
  },
  "required": ["status", "summary", "files_changed", "tests", "verification", "blockers", "follow_ups"]
}
```

## Command

```sh
claude -p --output-format json --json-schema "$SCHEMA" \
  --append-system-prompt "$RUNNER_PROMPT" --permission-mode acceptEdits \
  [--model sonnet] [--max-budget-usd 5] [--disallowedTools 'Bash(git push)' 'Bash(git push *)' ...] [--allowedTools 'Bash(pytest *)' ...] < task.md
```

Put `--disallowedTools` and `--allowedTools` last: each takes several values.
