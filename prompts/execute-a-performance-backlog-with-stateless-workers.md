# Execute a Performance Backlog with Stateless Workers

Use this after a read-only performance audit has produced task files, each with anchors, a drop-in fix, a proof that behavior does not change, and a test plan. One orchestrator session runs the backlog. It writes no code. Stateless workers implement tiny packets, stateless reviewers try to break them, and the orchestrator verifies each result, judges each review finding, and merges.

It extends "Stateless Atomic Tasks with a Test, Review and Fix Pipeline" with the rules that a performance change needs: the code must change cost without changing behavior.

```
Packets:
1. Cut each audit task into atomic packets: one function, one index declaration or one telemetry hook, plus its tests. At most about 60 changed product lines in at most 3 files.
2. If the code to change is not fully covered, add a "cover" packet first: characterization tests that pin today's behavior, with no product change.
3. Check every anchor (path, symbol, line range, SHA-256) against the integration branch before you write a packet. If the code changed in substance, mark the task stale. Do not invent a new fix.
4. Paste every fact into the packet: anchors, the behavior to keep, the exact change, the edge cases, the test names, the commands, the locked files and the done checks.

Tests for a change that must not change behavior:
1. Equivalence and characterization tests: the same inputs give the same outputs, side effects, order, errors and permissions. They pass on the old code and on the new code.
2. One cost assertion: a query count, rows read, a call-count spy, or an index check with EXPLAIN. It fails on the old code and passes on the new code.
3. Telemetry tasks add emission tests (fail on old, pass on new), non-interference tests (pass on both, also when the sink raises) and a label-safety test (bounded keys, no PII).
4. A test runs every changed product line. A small checker maps the coverage report onto the diff.
5. "Existing tests must not fail" means no failure outside a baseline that you record on the base commit before the first change.

Revert check (orchestrator and reviewer): put only the product files back to base and keep the tests. Only the cost, emission or new-behavior assertions may fail. If an equivalence test fails, the change altered behavior. If no test fails, the tests prove nothing.

Review and feedback:
1. A new reviewer for each round. It never edits code. It returns findings with file:line, severity, a concrete failure scenario and a suggested fix.
2. The orchestrator accepts a finding only with evidence it can confirm: a concrete failure, a broken rule, a broken behavior contract or a missing test. It rejects style preferences and claims the code disproves. It writes each decision with a reason.
3. Accepted findings go word for word into a fix packet for a new worker. At most three rounds, then mark the packet blocked with the open findings.

One shared test environment:
1. If the test server loads code from one path, gate every run: wait for other runs, take a lock file, record the paths, point them at the worktree under test, run, restore every path exactly (also after a failure), release the lock.
2. Run code that needs no shared server (unit tests, browser-free component tests) in parallel in each worktree.
3. Never run browser suites inside a packet. Run them at wave ends with one browser worker.
```

## Notes

- Workers report to files, not to messages. The orchestrator reads the files. This works on any agent platform and survives crashes.
- Do upstream-owned (vendored) code last, with minimal diffs, and mark those commits as upstream candidates.
- Another long-running project may own the same test environment. Respect its locks and its file locks, and plan packets on its hot files after it merges.
