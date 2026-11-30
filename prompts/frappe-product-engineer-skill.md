# Frappe Product Engineer Skill (Scoped TDD + Three Parallel Reviewers)

Prompt that makes a coding agent build a project-level Claude Code skill for large Frappe / ERPNext codebases. The skill makes one lead agent work as a Principal + Product Engineer: triage by size, slice large work, run scoped Red -> Green tests through quiet helper scripts that catch false greens, gate completion on three parallel reviewer subagents, and report only verified evidence.

## When to use

- A Frappe bench with many apps, where a full `bench run-tests` takes too long to run after each edit.
- You want agents to stop closing tickets with shallow patches and to stop flooding their context with test logs.

## Prompt

Copy the whole block. Every numbered requirement is part of the contract.

```text
Create a Claude Code skill named `frappe-product-engineer` under `.claude/skills/frappe-product-engineer/`
with SKILL.md, scripts/run-frappe-tdd.sh, scripts/run-frappe-checks.sh and tests/test-scripts.sh.
Make the .sh files executable. Prose must call the scripts through `bash <path>`.

SKILL.md
1. Frontmatter description is trigger-only: "Use when implementing a feature, fixing a bug, or
   refactoring Frappe/ERPNext code (...), at any size ...". It must not summarize the workflow.
   Keep the body short; point to the project's CLAUDE.md for general Frappe rules instead of repeating them.
2. Role & mindset: Principal + Product Engineer. Fix the real user workflow, not only the symptom. Respect Frappe
   conventions (DocTypes, controllers, hooks, permissions, transactions/savepoints, jobs,
   client/server boundary). An unrelated defect, even in the same file, is a follow-up, never part of the diff.
3. Triage Small / Medium / Large with a table (signal, plan, review gate). Large work is split into
   independently verifiable slices with a per-slice status block (todo -> in-progress -> review -> done).
   Plan and log location: with a task ID, the task's evidence folder; otherwise the session scratchpad.
   Never in an app's docs/ folder.
4. TDD loop: Red (fails for the expected reason) -> Green (minimal fix, lowest legal layer) ->
   mutation check (break the fix, the test must fail) -> refactor + checks -> milestone run of the
   whole app, plus the project's own gates (upstream lock verify, dependency verify, UI test mode).
   Never run the full suite after each edit. Tell the agent to give the Bash tool a long timeout for whole-app runs.
5. Pre-existing debt: `run-frappe-checks.sh --changed <base>` fails only on violations the diff added.
   For whole-app checks, run the same check on the base and compare. Fix only new violations; report old
   ones as residual risk.
6. Review gate before a task or slice is complete. Size it from the touched-file list, and make it fail
   closed (no nuance clauses):
   - SINGLE gate, one combined reviewer whose focus covers all three areas. Use it only when EVERY
     touched file is a frontend asset (.vue/.ts/.js/.css/.html under frontend/ or public/), a doc
     (docs/*.md, README.md), a translation file, or a test file.
   - FULL gate, three parallel reviewer subagents on the `sonnet` model: (1) Product & ERP domain,
     (2) Architecture, security & performance, (3) Test & regression. Use it for every other diff:
     any non-test .py, hooks, DocType JSON, patch or fixture. ("Refactor with no behavior change"
     can't be observed, so it is not a predicate.)
   Each brief, in order: role, spec, exact diff command, evidence (commands, result lines, log paths),
   focus checklist, output contract (severity, file:line, defect, failure scenario; no edits).
   Give reviewers the code and the spec, never your conclusion. Reviewers read logs; they do not run tests (shared test DB).
   A critical or high finding blocks completion until it is fixed with Red -> Green and re-checked by a NEW reviewer of the same type.
   Disputed findings need code or test evidence.
7. Report contract, in order: result, size and slices, changes (path:line + reason), verification
   (command, exit code, result line, log path; Red run; mutation check; project gates), review, risks left,
   next step. All reports, progress notes and results are in plain English: answer first, short sentences,
   common words, no unexplained codes or jargon, short bullets, exact facts, detail left in log paths.
8. A red-flags table: "exit 0 so it passed", "it passed the first time", "small, so skip review",
   "the reviewer is wrong", "I'll also fix this other bug", "the checks were already red".

scripts/run-frappe-tdd.sh (wrapper around `bench --site <site> run-tests`)
9.  Flags: --bench-dir, --site (fallback FRAPPE_SITE, then sites/currentsite.txt, whitespace
    trimmed), --app, --module, --doctype (name -> snake_case -> locate doctype/<snake>/test_<snake>.py,
    else fall back to bench --doctype; list the matches and exit 2 when several match),
    --test (repeatable; positional args too), --full, --failfast, --max-lines, --log-dir (default /tmp/frappe-tdd-logs).
10. Usage errors exit 2:
    - no target without --full;
    - --test without --module/--doctype;
    - --module together with --doctype;
    - --full with a narrower target;
    - a --test value containing "." (method names only);
    - an unwritable log dir.
11. Refuse a site unless "test" is a whole label of its name (regex (^|[._-])test([._-]|$)); allow an
    explicit --allow-non-test-site override. A substring match is not enough ("latest.prod" must fail).
12. Bench resolution: --bench-dir, then BENCH_DIR, then FRAPPE_BENCH_ROOT. Each env var, when set,
    MUST be a bench or the script dies; no silent fallback. Then search the cwd parents.
13. One UNIQUE log file per invocation (mktemp in the log dir, timestamp + random suffix). Parallel
    runs must never share or truncate a log. Capture stdout and stderr (bench prints results on stderr).
14. Keep bench in the script's process group (no `set -m`), so a group signal (Ctrl-C, a timeout that
    kills the group) reaches it too. Background commands start with SIGINT ignored, so exec bench through a
    tiny helper that resets SIGINT to default. Without the helper, Python never gets KeyboardInterrupt and
    Frappe skips its test cleanup (re-enabling the scheduler). On SIGTERM to the script, send the bench
    process tree (recursive `pgrep -P`) SIGINT first, then SIGTERM, then SIGKILL after a grace period. On
    SIGINT, only wait, then escalate. Print INTERRUPTED with the log path and exit 143/130. When the
    escalation was needed, say "forced: Frappe test cleanup did not run". A child that
    died from a signal also reports INTERRUPTED, not FAIL. No orphaned bench in any case.
15. Exit 3 = false green. Use it when:
    - the log says "Testing is disabled for the site" (Frappe exits 0 then);
    - no "Ran N tests" line exists (an unknown --test name also exits 0 in Frappe);
    - N is 0;
    - every test was skipped;
    - a requested --test name did not run. Parse the per-test status lines (strip ANSI;
      "   ✔ test_x" ran, "   ✖ test_x" ran and failed, "   = test_x" skipped, and
      and "x   ✔ test_x" with the "x" (expected failure) or "u" (unexpected success) in COLUMN 0, so
      anchor on /^(x|u)? +/, take the last field as the name and the one before it as the mark).
      Every requested name needs a ran mark. Build fixtures from captured real logs, not hand-written lines.
      A name that is missing or marked "=" means exit 3, even when other tests ran.
16. Sum "Ran N" and skipped/failures/errors across all test categories. The PASS line shows the totals.
17. On failure, print only:
    - each failing test's header (Frappe format: " FAIL  test_x (mod.Class.test_x)" with a leading space; also the "FAIL:" unittest format);
    - frames in test files or own code (configurable regex), each with its source line;
    - the deepest frame;
    - each exception line with a few detail lines (assertion diffs). The exception line is the first
      column-0 line after the frames, whatever the class is called (a custom `LedgerImbalance: ...` too),
      not just names ending in Error/Exception.
    Dedupe only within one test, never across tests. Print the full log path last.

scripts/run-frappe-checks.sh
18. Flags: --app (repeatable, required), --bench-dir (same resolution rules), --log-dir (default /tmp/frappe-tdd-logs),
    --no-js, --max-lines, --changed BASE. With --changed, check only .py files changed since BASE plus
    untracked ones, and fail only on NEW violations. A helper runs ruff with JSON output on the working
    file and on `git show BASE:./file` (stdin + --stdin-filename). It compares per-file counts of
    (code, message), ignoring line numbers. It prints the new ones as file:row:col lines and the
    count of old ones. For renamed files (git diff --name-status -M), read the base copy from the old path.
    If ruff exits with anything other than 0 or 1, or prints non-JSON, the helper fails (exit 2); a ruff
    that cannot run never reads as "no violations".
19. Checks:
    - ruff check: bench env, then PATH, then uvx pinned to the ruff-pre-commit rev in the app's
      .pre-commit-config.yaml when present (strip a trailing "# comment", quotes and the leading "v");
    - mypy, only if configured (mypy.ini, pyproject [tool.mypy], setup.cfg [mypy]);
    - npm run lint / typecheck in the app root package.json AND frontend/package.json. Skip the frontend one when the root script already starts with "cd frontend".
20. A configured check whose tool is missing or cannot start (probe uvx with --version) is MISSING
    and fails the run. Each npm PASS line shows the script body, so a no-op like "true" is visible.
    If every check was skipped, print NO CHECKS RAN and exit 3.
21. One unique log file per run, as in the test wrapper. Print concise PASS/FAIL/SKIP/MISSING lines and the first error lines.

tests/test-scripts.sh
22. A behavior test for every rule above. Use a fake bench whose env/bin has stub bench/ruff/uvx
    binaries driven by env vars (output, exit code, sleep, pid file, args file), so each case runs in seconds without a database.
    Include:
    - two parallel runs started in the same second;
    - the all-skipped case, and a requested test that was skipped while another ran;
    - signals: SIGTERM to the script (the stub must see SIGINT first), SIGINT to the process group, and
      SIGKILL to the process group. No stub may survive any of them. Start the script through the SIGINT
      reset helper, as a real foreground run would be;
    - two failing tests that share a helper frame, and a custom exception class;
    - --changed with only old violations (pass), with new ones (fail), with a broken ruff (fail), and a
      pure git mv (pass);
    - an expected-failure test named with --test, and a bench that ignores SIGINT (forced stop);
    - all checks skipped;
    - a commented pre-commit rev.

Verify: run tests/test-scripts.sh and show that each test fails before its fix and passes after.
Then run `bash -n` on every script, and run the wrapper for real on a test site: one passing module,
one failing module, one all-skipped module, and a wrong --test name.
```

## Notes

- **Why the false-green rules matter:** in testing, a wrong `--test` name and an all-skipped module both made a naive wrapper print `PASS`. So did two parallel runs that shared one log file.
- **Shared dev databases** can cause lock-wait timeouts while test records are created. Report them as environment noise, not as a script defect.
- **Cost:** the review gate is the most expensive part. Requirement 6 allows one combined reviewer only
  for frontend, doc, translation and test-only diffs. Every backend file gets three reviewers. That rule
  fails closed: in testing, a content-based rule ("touches ledger or permission code") let row-lock and
  self-approval changes through with one reviewer.
- **Signals:** a test blocked inside a database call may not react to SIGINT within the grace
  period. The SIGTERM/SIGKILL escalation then stops it, and Frappe's cleanup is skipped.
