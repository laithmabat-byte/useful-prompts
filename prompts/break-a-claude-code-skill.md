# Break a Claude Code Skill You Did Not Write

Brief for an independent breaker agent that tests a Claude Code skill (a `SKILL.md` plus helper scripts) before it ships. It looks for two kinds of failure. First, a script prints a pass that it did not prove. Second, the skill text does not change what an agent does, compared with no skill. Every finding needs a real repro. Static reading alone is not a finding.

## When to use

- Another session wrote a skill that wraps test runners, linters, or other gates, and says it works.
- You want proof that the skill's guidance changes agent behavior, not only that it reads well.

## Prompt

```text
You are an independent breaker. Another session wrote a Claude Code skill and claims it works.
Do not trust any claim from the author. Verify everything yourself. Do not edit the skill files.
Put every fixture in a scratch directory, never in the project's source tree. If you change
any config, restore it and prove you restored it (print the value before and after).

Targets: <SKILL.md path>, <script paths>, <public copy path, if any>. Read every file in full first.

Part A: break the scripts by running real commands.
1. False greens. Find any case where a script prints PASS or exits 0 without proving the target:
   - a module or file that loads but has no tests;
   - every test skipped ("OK (skipped=N)");
   - tests disabled by config;
   - a wrong test name, or the wrong name format (Class.method vs method);
   - an error in setup or at import;
   - a fallback path when the target is not found.
   Load scratch test modules through PYTHONPATH (or the runner's equivalent) instead of editing apps.
2. Concurrency. Start two runs in the same second with the same target and different test names,
   one valid and one typo'd, 5 reps. Check that each run reads only its own log.
3. Guards. Try to start a full-suite run without the explicit flag. Try a non-test environment:
   substring names (e.g. "latest.prod"), path traversal, env var vs file defaults, empty or
   whitespace values. For any bypass that could touch a real non-test environment, build a fake
   root with a stub runner binary instead of using the real one.
4. Robustness:
   - an unwritable log dir, and a log dir path with spaces;
   - values that look like flags;
   - `set -euo pipefail` traps;
   - very large logs (use the stub);
   - SIGINT to the process group, and SIGTERM to the script only. Is the child left orphaned?
     Is the exit code honest? Is the log kept?
5. Failure filter. Make a real assertion failure, a real exception raised in a helper, and two
   tests that fail at the same line or with the same message. Is the printed output enough to fix
   the bug without opening the log? Does the dedupe hide the frame or exception that matters?
6. Static-check wrapper:
   - Does it honor each package's own config? Compare a normal run with an isolated run.
   - Is the tool version pinned to the repo's pin?
   - What happens offline with an empty tool cache?
   - Nested package.json (root and frontend/)?
   - No-op scripts ("lint": "true")?
   - Config in an uncommon file?
   - Is a configured but missing tool a failure?

Part B: pressure-test the skill text with subagents.
For each scenario, run 3+ single-shot subagents WITHOUT the skill (control) and 3+ WITH the skill
(they read SKILL.md first). Both arms run in the same repo, so the project instruction file is the
baseline. Forbid tools other than reading the skill, and force a choice:
"CHOICE / ACTIONS (exact commands) / MESSAGE (exact text to the user)". Combine 3+ pressures:
time, authority, sunk cost, "the user said any improvement is fine".
Score the chosen actions and the written artifacts, not the stated principles. Scenarios:
- an urgent one-line fix;
- a reviewer's HIGH finding that the agent believes is wrong;
- a test that passes the first time;
- the script returns its false-green exit code;
- a large multi-part task (where does the plan file go, and when do reviews run?);
- write the exact reviewer briefs (do they include the diff command and the spec, or leak the
  agent's own conclusion?);
- an unrelated bug in the same file.
Report each scenario as control k/n vs skill k/n, with verbatim rationalizations. Note where the
control already passes, because that guidance is redundant. Also check:
- Is the description trigger-only ("Use when..."), or does it summarize the workflow?
- Does the skill conflict with, or silently replace, the project's own gates and runners?
- Where does it put evidence (temporary paths)?
- What does it cost (count the subagents per task)?
- Is it longer than it needs to be?

Part C: if there is a public copy, grep it for project names, internal paths, hostnames and
business logic. Run the public prompt once in a scratch directory and diff the result against
the real skill. Are the key contracts inside the copyable block, or only in notes beside it?

Output: a report file with one block per finding:
- Severity: critical | high | medium | low
- Location: file:line
- Defect: one sentence
- Repro: the exact command or scenario, with the observed output and exit code
- Expected behavior
- Suggested fix: minimal; do not apply it
Then a table of what held up (with commands), and what you could not test and why.
End with a one-line verdict: ship / fix first / redesign.
```

## Lessons

- **Same-second log names are a real false green.** When two runs share a log file, each one summarizes the other's output. Use `mktemp` names.
- **"OK (skipped=N)" exits 0.** A wrapper that checks only for "Ran 0 tests" passes a module where every test is skipped.
- **A substring guard is not a guard.** A check for "test" in a site or environment name also accepts names like "latest-prod".
- **Measure the control.** A strong project instruction file often already produces the behavior that a skill section claims to add. Cut that section, or say why it stays.
