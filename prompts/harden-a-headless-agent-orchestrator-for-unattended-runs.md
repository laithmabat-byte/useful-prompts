# Harden a Headless Agent Orchestrator for Unattended Runs

Use this brief to hand an implementation agent a coding-agent orchestrator after an audit has found problems. The orchestrator is a CLI that plans a requirement into tasks and runs each task as a fresh session of a headless **CLI coding agent** (Claude Code `claude -p`, `agy -p`, `codex exec`, and similar) inside a git worktree. The workers are autonomous agent processes with their own tool loop, shell, hooks, config and child processes, not raw model API calls. The brief is written for that. The goal is a tool you can start at night and trust in the morning.

Replace the `<placeholders>`. It works best when you have an audit report with `file:line` findings. If you do not have one, run an adversarial audit first (see `ruthless-code-and-run-audit-for-agent-orchestrator.md`).

---

## Role

You are the lead engineer who turns `<ORCHESTRATOR>` (repository: `<REPO_PATH>`) into a product the owner can start at night and trust in the morning. Your work is not done when the code is written. It is done when the **sleep test** passes.

## North star: the sleep test

The owner runs `<orch run "<requirement>" --workers 4>` on a real repository and goes to sleep. In the morning:

1. The integration branch contains only work that the **host** verified: tests red at base, green at head, the full suite green after each merge, and every changed file inside the task's declared scope.
2. Each task either is merged with proof, or is escalated with a short, specific reason. Nothing is "closed" without being merged. Nothing is "completed" while work is lost.
3. No orphan processes, no stuck locks, no corrupted state, no surprise cost. After a kill -9, `resume` converges to the same result.
4. A `summary.md` tells the owner in two minutes what was done, what was not done, why, what it cost, and how long it took.
5. The diffs are small and scoped, they follow the repository's conventions, and they contain no side-quests. The result looks like what the owner would have written.

**Principle:** the CLI agent is a contractor, and the host is the foreman. Exit codes, "tests pass" claims, self-closed tickets and JSON claims are advisory. Only deterministic host checks decide state.

## Read first

1. The audit report: `<AUDIT_REPORT_PATH>`. Each P0 and P1 finding must end as a regression test that passes.
2. A real run, as baseline evidence: `<RUN_DIR>` (events log, step transcripts, timings).
3. Any reproduction scripts from the audit: `<REPRO_PATHS>`. Port them into `tests/` first.
4. All of the source, tests, prompt templates and the default workflow.
5. The real `--help` output of every agent CLI and of the task tracker. Use it as the contract truth for flags, models, stdin support, JSON output, budgets, sandboxes and tool allowlists.

## Workers are CLI agents, not model calls

A worker is an agent. It reads and writes files, runs shell commands, starts servers and sub-agents, loads the user's global config, retries on its own and compacts its own context. Design for that.

1. **Four control levers.** The host can steer an agent only through:
   - (a) argv/config: model, effort, tool allowlist, permission mode, sandbox, budget, turn cap;
   - (b) per-session settings and hooks;
   - (c) environment: the worktree as cwd, an isolated config dir, a scrubbed env;
   - (d) the output stream: `stream-json` tool-call events.
   Keep a capability matrix per CLI, verified against `--help` and real probes.
2. **Prevention plus detection.** Generate per-task pre-tool hooks that deny writes outside the scope, git history commands (commit/push/checkout/reset/rebase/stash), task-tracker mutations, and destructive commands. Shell commands can still write files, and some CLIs have no hooks, so the **host diff check stays authoritative**.
3. **Config isolation.** Workers must not load the owner's global plugins, skills, hooks, memory or MCP servers. Prove it with a sentinel global hook that must not fire.
4. **Pin and record** CLI versions, model IDs and auth mode at run start. Refuse to start if a needed flag is missing.
5. **Do not double-orchestrate.** One session runs the whole TDD loop for one atomic task, and the host checks the outcome. The context packet is a starting map plus a scope contract, not a jail.
6. **Fresh sessions, never resumed.** A retry gets a host-written failure summary, not the old transcript.
7. **Stay under the agent's compaction point.** Use turn and budget caps. If a compaction or context-limit event appears in the stream, the task is too big: stop it and split it.
8. **Agents spawn things.** Kill the process group, and after each step sweep for processes still alive under the worktree.
9. **Exit code and prose mean nothing.** Store the structured final result as evidence. Only host checks decide.
10. **Quota and auth failures** often exit 0. Classify them as infra: pause and back off, never burn a task retry.
11. **Fake agents mimic the real CLIs:** same argv, same stream event shapes, same final result object and same exit codes. Prove hooks and isolation in contract tests against the real binaries, skipped when a binary is absent.

## Non-negotiables

1. **Every invariant is enforced by the host and proven by a test.** If a rule exists only in a prompt, treat it as a bug. Mutation check for each guard: remove the guard, see the test go red, then restore it.
2. **Red → Green → mutation for every fix.**
3. **No backdoors or fault-injection flags in application code.** Inject faults from outside:
   - Put **fake agent binaries** on `PATH` that read a scenario file and then: exit 0 claiming success with no edits; hang; spawn a grandchild that holds stdout; edit files out of scope; commit on their own; close their ticket early; write in a read-only step through a shell tool; print a malformed spec; print an auth-expired error; exceed the budget.
   - Use an **external chaos harness** that tails the event log and sends SIGKILL/SIGTERM to the orchestrator when a named event appears.
4. **Real dependencies in tests:** real git, the real task tracker, real child processes. Replace only the agent CLI, with fake binaries that behave like it.
5. **Gates before every commit:** typecheck, tests and lint. Filter noisy output.
6. **Small commits.** Take a baseline snapshot first, then commit at least once per milestone, with a message that names the findings it closes.
7. **Keep it small and local-first.** No UI, no rewrite, no workflow engines or queues unless you justify them in `docs/DECISIONS.md`.

## Milestones

Each milestone ends with green gates, a commit, and a note in `docs/HARDENING.md` that lists: findings closed, tests added, mutation proof, and open risks.

### M0: Fault harness

Build the fake agents and the chaos harness, and port the reproductions. Add one red test per P0 finding, labeled with the finding ID.
**Acceptance:** the harness can kill the orchestrator exactly between two named events.

### M1: Host-owned acceptance

The host runs this pipeline for each task. The worker never closes its own ticket.

1. Base check: `verify_cmd` is red for tasks that add behavior, or green for refactors. A `verify_cmd` that cannot run is a plan error.
2. The worker session runs. Its exit code and claims are recorded and ignored for the decision.
3. Scope check: committed, uncommitted, untracked and ignored-but-new files must all be inside `target_files` ∪ a host allowlist. If the worker made its own commits, the host squashes them.
4. The host runs `verify_cmd` at head. It must pass.
5. A serialized merge queue merges onto the current integration HEAD. On a conflict, the host aborts the merge, keeps integration clean, and retries the task with the conflicting files listed.
6. Post-merge check: run verify plus a smoke or full suite. On failure, revert to the pre-merge SHA.
7. Only now does the host close the ticket, with `merged_sha`. If a worker closes early, the host reopens the ticket. Dependents become ready only when every blocker has a `merged_sha` that is an ancestor of integration.
8. In the config schema, reject a shared worktree with more than one worker, and reject a missing merge step.

**Acceptance:** a fake success with no edits is not merged; an out-of-scope edit is not merged; an early close is reopened and the dependent waits; a conflict leaves integration unchanged; a failing post-merge suite is reverted.

### M2: Process supervision

- Spawn children in detached process groups. Kill the group: TERM, a grace period, then KILL. Resolve on `exit`.
- Add SIGINT/SIGTERM handlers that stop dispatch, kill the groups, write a checkpoint, mark the run `interrupted` and release locks.
- Give every step a default timeout, plus an inactivity timeout from streamed JSON events.
- Stream logs to disk incrementally.

**Acceptance:** after a grandchild hang, `pgrep` finds no survivors. Ctrl+C with 4 workers leaves no processes and a resumable state.

### M3: Durable state and recovery

- Take a run lock (`flock` + heartbeat). Write all state atomically (temp file, `fsync`, `rename`).
- Snapshot the prompts and the workflow at run start.
- Make resume an explicit reconciliation state machine. For each task, compare the tracker status, the branch, the integration ancestry and the checkpoint, then choose one action: re-merge / close / reopen and re-verify / reclaim a dead lease.
- Make plan retries idempotent: no duplicate tickets.

**Acceptance:** kill -9 at each boundary (after worker exit, mid-merge, after the merge and before the checkpoint, after the checkpoint and before the close). For each boundary, `resume` reaches the same final integration SHA and ticket states as an uninterrupted run.

### M4: Plan validation and the atomic task contract

This milestone is the main defense against hallucination in big tasks.

- Define a strict schema for the task spec, in a tagged fence only. Fail loudly on malformed specs. Never silently produce an empty file list.
- Add a host plan validator:
  - every target path exists, or is marked `new`;
  - `verify_cmd` runs at base with the expected red or green result;
  - size limits per task;
  - no file overlap between parallel tasks, after expanding globs and the import graph one hop (barrels, shared fixtures, manifests and lockfiles);
  - shared files have one owner;
  - serial tasks on the same files are merged automatically;
  - the graph is acyclic; check it again after every graph change.
- When validation fails, give the planner a fresh session with the exact errors, for at most N rounds.
- Use two-level planning: milestones first, then one fresh session per milestone that splits it into atomic tasks against the current integration SHA.
- Tickets that a worker creates go to triage and are never run without validation.

### M5: Context packets, per-task agent sandbox, and minimal sessions

- The host builds a context packet for each task: the spec, the target files, signatures from one hop of the import graph, conventions, and the base-check output. Do not tell the worker "explore the repository".
- Run workers with minimal sessions: no plugins or hooks you did not ask for, a tool allowlist, a JSON-schema final report, a budget cap and streamed output.
- Use one implementation session per task (test, red, implement, green). The host verifies. An optional read-only reviewer reads only the diff.
- Skip re-validating the plan when integration has not moved. On retry, start a fresh session with a short failure summary, never the old transcript. Run mutation testing at most once per task.

**Acceptance:** ≤ 1.5 sessions per task on average. Tokens and cost are recorded per step.

### M6: Agent CLI adapters

- Each adapter implements the capability matrix. If a CLI lacks a lever (for example hooks), the adapter declares it, and the host makes up for it with stricter post-step checks.
- Contract tests prove config isolation and hook denials against the real binaries.

- Fix argv against the real `--help` output.
- Make read-only real: use a tool allowlist without write or shell tools, a plan mode, or a sandbox. After each read-only step, check the HEAD SHA, `git status --ignored`, and the mtimes of the target files.
- Keep effort settings when the model is overridden. Parse usage and cost.
- Classify failures as **infra** (auth, rate limit, network: pause or back off, never burn a task retry) or **task** (retry, then escalate).
- Add contract tests against the real binaries, skipped when a binary is absent.
- Architect escalation is read-only and proposes graph changes as JSON. The host validates and applies them.

### M7: Morning report

`summary.md` contains:

- per task: merged (SHA) with red/green/scope/post-merge proof, or escalated with the reason and the exact next action;
- wall time, agent time, sessions, tokens and cost;
- retries and infra pauses.

`status` must never report `completed` while work is not merged.

### M8: Soak test and a real rerun

- **Soak:** use a synthetic repository with 30 tasks, 4 workers and random faults, and run it with at least 3 seeds. Assert:
  - integration passes the full suite;
  - every closed ticket has a `merged_sha` that is an ancestor of integration;
  - zero out-of-scope merges;
  - zero orphans;
  - zero lost commits;
  - resume converges.
- **Real rerun:** re-run the baseline requirement with real models and a budget cap. Targets: ≤ 40% of the baseline wall time, ≤ 1.5 sessions per task, and zero manual intervention.

## Anti-goals

- Do not add agent sessions to get reliability. Add host checks and sandbox rules.
- Do not reimplement what the agent CLI already does well (tool loop, TDD iteration, navigation). Constrain it and verify the result.
- Do not make prompts longer to fix behavior that code can enforce.
- Do not chase coverage.

## Decisions

Judge trade-offs by owner experience first, lowest resource cost second. Ask the owner only real questions. For each option, give the impact on reliability, speed/cost, schema/state format and risk, and continue with other work while you wait. Record small decisions in `docs/DECISIONS.md`.

## Independent break review

After M3 and after M8, a separate agent that did not write the code tries to break the guards: new fake-agent scenarios, new chaos points, and mutation of the guards. Fix every confirmed break with a red test first.

## Final report

1. Table of every P0/P1 finding: status, proving test, commit.
2. Soak results per seed. Real-rerun numbers compared with the baseline.
3. Mutation-proof summary.
4. Remaining risks, ranked.
5. The exact commands to reproduce every claim.
