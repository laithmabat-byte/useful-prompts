# Implement a removal design end to end

Use this brief when an approved design deletes a feature surface (DocTypes, tables, roles, settings UI, endpoints) and moves the remaining behavior into code. It takes the design from plan to a verified branch, with measured results.

## The brief

```text
Implement the design <path/to/design.md> in <repo>. Background (read, do not implement): <path/to/findings.md>.
Read both in full, and the repo's agent instructions, before you change anything. If the design has a section of later decisions, that section overrides any earlier line it conflicts with. The owner has approved the design.

Workspace:
- The main checkout may have someone else's uncommitted work. Do not touch, stash, or commit it. Work in a new git worktree on a new branch "<branch>" from "<base>".
- Run tests only on the local test environment <bench/site>. Never on a production host. Do not connect to it.
- Before you plan, check that the test environment really runs this repository (where its app links point, which apps and database it has). If it does not, ask before you change any shared environment.

Method:
1. Before the plan, use read-only explorer agents to confirm every file:line reference in the design. References drift.
2. Record the "before" numbers first, on the unchanged branch: test-suite results (save the names of the failures that already exist), line counts (code and tests separately), bundle sizes, tables and rows in scope, and a query-count probe of one representative request with stubbed external services.
3. Write the plan into <plans dir>. Small tasks, each with exact files, failing tests first, and a commit message. Order the tasks so the system stays migratable and the main user flow keeps working after each one:
   a) add the code-defined replacement, not yet used
   b) switch every reader to it
   c) permissions and roles
   d) behavior and contract changes
   e) UI and settings
   f) delete the old schema and code, plus one idempotent migration patch
   g) remaining test cleanup and docs
   Add a "decisions the design leaves to the builder" table, and have a senior reviewer check that table before task 1.
4. Execute with one fresh implementer subagent per task, then one fresh reviewer per task (correctness and security, plus the project's review checklist). Start the next task only when the reviewer passes. Run a short scoped re-review after every fix round.
5. TDD for every task: write the failing test, see it fail for the expected reason, write the code, see it pass. Tests must check real behavior (permissions, the main flow, patch idempotency, no reads of deleted tables), not coverage.
6. After the last task: run a code simplifier once on the changed code only, then a whole-branch review on the most capable model with ONE fix wave and one re-review.
7. Verify on the final HEAD: the full test suites, migrate twice on a copy of a site that still has the old schema, a fresh install plus two migrates, and a browser check as a normal admin user (not the superuser).
8. Measure the "after" numbers the same way as the "before" numbers.

Rules:
- The design decides. If a step conflicts with the code or is impossible, stop that task and report it. Do not invent another design.
- Delete, do not hide. No feature flags or disabled switches for removed features.
- Do not change a test only to make it pass. Find the cause of an unexpected failure first.
- Never add test-only, cleanup, or bypass endpoints to application code.
- Keep docs in sync in the same commit as the code they describe.
- Commit after each task. Do not push, deploy, or open a pull request unless asked.

Report at the end, short:
- For each task: done or blocked, the commit SHA, the test command and its result.
- The measured before/after table.
- Each departure from the design, and why.
- Open questions that need the owner's decision.
```

## Lessons from using it

- A test that opens a page or calls code that commits can leave rows in the shared test database. Those rows break other suites later. Check for leftover rows after a new test file runs.
- Repeated add-column and drop-column cycles in MariaDB tests can hit "Row size too large". Rebuild the tables the test changed in its cleanup.
- A long-running service may keep state on disk (for example, saved sessions). The migration must move that state to the new configuration, or the next request must push the new configuration.
- Read every "missing key means false" flag against what the server really applies. A flag that reports "configured in the file" can turn a feature off in production even though the server provides a default.
- Rerun the migration checks after the last fix wave. A late fix can add a patch step that the earlier checks did not run.
