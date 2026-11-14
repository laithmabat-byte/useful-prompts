# Stateless Atomic Tasks with a Test, Review and Fix Pipeline

Use this when one orchestrator session hands work to several worker sessions or subagents over a long run. Workers crash, get cleared or switch tasks. If a task depends on what a worker remembers, the run breaks. This model makes every task a complete, self-contained packet, puts tests into every change, and sends each change through an independent verify-and-review step and a fix step.

Paste the block below into the orchestrator prompt. Replace the `<...>` parts.

```
Task model:
1. Every task you send is stateless and atomic. A worker must be able to do it with no memory of earlier tasks.
2. Atomic means one behavior change with its tests, in a small diff. Split a task that holds more than one change into subtasks, and add them to the task board with their own dependencies and file locks.
3. A task packet holds everything the worker needs, pasted in full:
   - the task ID and a one-sentence goal
   - the task details and the existing behavior it must keep
   - the locked files, which are the only files it may change
   - the base commit: the current head of the integration branch
   - the tests to write and the exact commands that run them
   - the checks that mark it done, and the report format
4. The worker starts each packet from the base commit (`git switch -C <worker-branch> <base>`), only if `git status` is clean.
5. A chain of tasks passes context only through merged code and the packet. Any free worker can take the next task of a chain. Give out a task only after its dependencies are merged.

Tests in every task:
1. Every code change adds the tests that prove its behavior: unit tests for logic, integration tests for server code, browser tests for UI behavior that unit tests cannot load.
2. A test checks real behavior: results, status codes, permissions and data. Do not write a test only for coverage. Do not add cleanup or backdoor endpoints to application code.
3. Write the test first. If the change adds or fixes behavior, the test must fail before the change and pass after it. The report shows both runs.
4. Run only the tests of the task, plus the type check and the linter. Run them on a local environment only, never on production.
5. The full suites run only at the end of a wave and before release. A slow, flaky suite (for example the browser suite) runs in the background and writes new failures to an issues file instead of blocking.

Pipeline for each task. A task is done only after these steps:
1. Implement. A worker gets the packet, writes the tests and the change, commits and reports.
2. Verify and review. A different worker, or a fresh subagent, gets a stateless review packet: the task packet, the branch and the commit range. It:
   - runs the task tests again and confirms that they pass
   - for a change of behavior, reverts the code change, keeps the tests, and confirms that the new tests fail
   - reviews the diff against the project rules and the task checks
   - sends each finding with file:line, severity and a concrete failure scenario, and does not edit code
3. Fix. Send the findings in a new stateless fix packet: the task packet, the findings word for word and the branch head. Any free worker can take it. It fixes each finding, adds a test for each bug, and runs only the task tests.
4. Repeat steps 2 and 3 until the review has no findings, for at most three rounds. If findings remain, mark the task as blocked and record why.
5. Merge into the integration branch, mark the task done and record the merge commit on the board.

Worker prompt: "You are worker <wN>. Work only in your own worktree and branch. Each message from the orchestrator is a complete task packet. Do only what the packet says, and assume nothing from earlier tasks. Read the project rules before each packet. Report to the sender of the packet. Do not edit the task board."
```

## Notes

- The revert check in step 2 catches tests that pass whether or not the change is there.
- Keep the run state (task states, merge commits, decisions) in a committed board file, so a new orchestrator can continue after a crash or a cleared session.
- If a worker cannot unit-test a file type (for example single-file UI components), say so in the task model and name the test layer that covers it.
- Do not start browser or full-suite runs "early" to save time: they run only after all coding is merged, when the owner says so. Until then, each task, review, fix and merge runs only the tests of its own code area.
- A merge runs only the merging task's tests, so it can leave another task's test stale. Expect the final full run to find these; fix the test when the code is right.
- When a merge command is piped into `tail` or similar, use `set -o pipefail` and do not chain the next step after it, or a failed merge goes unnoticed.
- Stacked tasks (B built on A's unmerged head) merge in order; give the later worker the fixed head of the earlier task to merge in.
- Ask the owner to clear each worker session after its task; packets are stateless, so nothing is lost, and long contexts slow workers down.
- Keep a short state file for the orchestrator itself (open tasks, worker addresses, next steps), so its own session can be compacted at any time.
