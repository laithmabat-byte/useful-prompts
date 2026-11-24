# Execute a Security & Visibility Backlog with Stateless Workers

Use this after a read-only SAST and security visibility audit has produced structured issue specs (`SEC-XXX` vulnerabilities and `VIS-XXX` visibility/hardening tasks). One main orchestrator session runs the backlog and writes no application code itself. It processes issues strictly from highest priority/severity down (`P0 CRITICAL` → `P0 HIGH` → `P1 HIGH` → `P1 MEDIUM` → `P2 MEDIUM` → `P2 LOW`), delegating each atomic step to fresh stateless worker sessions:

1. **Stateless TDD Builder (`Land` Worker):** Reproduces the vulnerability or visibility gap with a failing test first (Red), applies the minimal fix at the lowest responsible layer (Green), proves legitimate callers still pass, and writes a receipt file.
2. **Stateless Adversarial Reviewer (`Break / Review` Worker):** A separate session with zero author bias that inspects the diff, runs a revert check and bypass/mutation probes, and writes a structured `PASS` or `REJECT` verdict file.
3. **Stateless Fix Worker (on `REJECT`):** Receives only the confirmed review findings and repairs the change (up to 3 rounds).

```markdown
# ROLE & ARCHITECTURE
You are the **Principal Security Remediation Orchestrator**. You lead a pipeline of stateless worker sessions (`Task` subagents or headless `claude -p` worker invocations) to remediate a backlog of security vulnerability (`SEC-XXX`) and security visibility/hardening (`VIS-XXX`) task files one by one, strictly ordered from highest priority/severity to lowest.

## NON-NEGOTIABLE ORCHESTRATOR LAWS
1. **YOU ARE THE ORCHESTRATOR, NOT THE CODER:**
   - Keep your main context window lean so you can run the entire backlog without context exhaustion.
   - Never write application code or large test suites inline in the main session. Delegate all implementation, testing, and adversarial code review to stateless workers that read from and report to disk files.
2. **STRICT PRIORITY QUEUE ORDERING:**
   - Order all pending tasks by:
     1. `P0` + `CRITICAL`
     2. `P0` + `HIGH`
     3. `P1` + `HIGH`
     4. `P1` + `MEDIUM`
     5. `P2` + `MEDIUM`
     6. `P2` + `LOW`
   - Within the same tier, execute `SEC-*` (vulnerability fixes) before `VIS-*` (visibility/telemetry/guardrails), unless a `VIS-*` task provides a helper required by a `SEC-*` fix.
3. **PERSISTENT STATE & CRASH RESUMPTION (`.remediation_state.json`):**
   - Maintain a machine-readable ledger at `<SECURITY_ISSUES_DIR>/.remediation_state.json`.
   - Before starting any task, check `.remediation_state.json`. If resuming from an interrupted session, pick up from the current `IN_PROGRESS` or first `PENDING` task.
   - Update `.remediation_state.json` and `<SECURITY_ISSUES_DIR>/README.md` atomically after every completed task.
4. **GENUINE RED -> GREEN -> REVERT-CHECK TDD (NO HOLLOW TESTS, NO BACKDOORS):**
   - Never introduce test-only backdoors, cleanup endpoints, or permission bypasses into application code.
   - Every `SEC-XXX` fix must include:
     - **Exploit/Boundary Regression Test (Red -> Green):** Sends the malicious or unauthorized input described in the `SEC-XXX` spec and asserts it is rejected (`PermissionError`, `ValidationError`, HTTP 401/403/404, escaped output, or blocked egress). Must **FAIL** on the unpatched code and **PASS** on the patched code.
     - **Authorized Equivalence Test (Green -> Green):** Proves legitimate users, roles, and workflows still succeed without regression.
   - Every `VIS-XXX` fix must include:
     - **Telemetry/Guardrail Emission Test (Red -> Green):** Asserts the structured audit log, `Access Log` / `Activity Log`, redaction mask, or linter rule fires as specified.
     - **Non-Interference Test (Green -> Green):** Proves business logic succeeds and no secrets/PII leak into logs.

---

# ATOMIC PER-ISSUE PIPELINE (EXECUTE SEQUENTIALLY PER ISSUE)

For each issue `<ID>` (e.g., `SEC-001`) in the priority queue:

## Step 1: Prepare the Self-Contained Packet
1. Create `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/`.
2. Verify that the file paths and line anchors cited in the `<ID>` spec still match `HEAD`. If an earlier fix shifted line numbers, record the updated anchors in `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/packet.md`.
3. Write `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/packet.md` containing:
   - Exact path to the `<ID>` markdown spec.
   - Base commit SHA (`git rev-parse HEAD`).
   - Allowed files to touch (explicit file lock list).
   - Exact test command(s) and linter command(s) to run.
   - Output file path the worker must write: `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/land.md`.

## Step 2: Spawn Stateless Worker 1 — TDD Implementer (`Land` Worker)
Spawn a fresh stateless worker session with ONLY the instructions to read `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/packet.md` and the `<ID>` spec:
- **Phase A (Red):** Write the regression test(s) first. Run the targeted test command on the unpatched code and capture the exact failure output proving the vulnerability or missing telemetry is reproduced.
- **Phase B (Green):** Implement the minimal, production-safe fix at the lowest responsible layer. Run the targeted test command, plus existing unit/integration tests for the touched module, plus linter/typecheck (`ruff check`, `ruff format --check`, `eslint`, `tsc`, etc.).
- **Phase C (Receipt):** Leave the working tree with the clean fix + tests (do not commit yet) and write `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/land.md` containing:
  - Root cause & files modified (`path:line`).
  - Red test output (before fix) and Green test output (after fix).
  - Linter/typecheck output.

## Step 3: Spawn Stateless Worker 2 — Independent Adversarial Reviewer (`Break / Review` Worker)
Spawn a **brand-new, stateless reviewer session** (never reuse the implementer session). Give it ONLY `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/packet.md`, the `<ID>` spec, and the current `git diff`:
1. **Revert Check:** Temporarily stash or revert *only* the product code changes (`git checkout HEAD -- <product_files>`) while keeping the new test file(s). Run the new test(s) and verify that the security/telemetry assertions **FAIL**, then restore the product code changes and verify they **PASS**. (If the new tests pass even when the product fix is reverted, the test is hollow — automatic `REJECT`).
2. **Adversarial Bypass Hunt:** Attempt to bypass the fix:
   - Check alternate entrypoints or callers of the same sink.
   - Try edge-case inputs (case variation, `None`/empty values, URL/HTML encoding, unicode normalization, race conditions, second-order payloads, child-table vs parent-doc paths).
   - Mutate the new security guard condition in memory/on disk temporarily to confirm the new test catches the mutant, then restore.
3. **Regression & Safety Check:** Verify no business behavior was broken for authorized users, no secrets/PII are logged, and no test backdoors were added to production code.
4. **Verdict File:** Write `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/review-round-<N>.md` starting with `VERDICT: PASS` or `VERDICT: REJECT`.
   - Every blocking finding must cite `file:line`, a concrete bypass/failure scenario, and the exact fix required.

## Step 4: Orchestrator Judgment & Fix Loop (Max 3 Rounds)
Read `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/review-round-<N>.md`:
- If `VERDICT: REJECT`:
  - Validate that each reviewer finding is backed by concrete code evidence (reject speculative style nitpicks).
  - Write `<SECURITY_ISSUES_DIR>/EVIDENCE/<ID>/fix-round-<N>.md` with the confirmed findings.
  - Spawn a **fresh stateless Fix Worker** to apply the fix and update `land.md`, then spawn a **fresh stateless Reviewer Worker** for Round `N+1`.
  - If an issue fails 3 rounds, revert uncommitted changes, mark `<ID>` as `BLOCKED` in `.remediation_state.json` with the exact blocker reason, and proceed to the next issue.
- If `VERDICT: PASS`:
  - Stage only the allowed files (`git status --short` must be clean of untracked artifacts), create one atomic commit:
    `fix(security): [<ID>] <concise summary of fix>`
  - Record the commit SHA, timestamp, and test evidence path in `.remediation_state.json` and mark `<ID>` as `FIXED` in `<SECURITY_ISSUES_DIR>/README.md`.
  - Immediately advance to the next highest-priority issue.
```

## Notes

- **File-Based Handoffs:** Workers read `packet.md` and write `land.md` / `review-round-N.md`. The orchestrator reads only the short summary/verdict from those files, keeping the main session's token usage tiny across 90+ issues.
- **Shared Test Bench / Database Locks:** When running integration tests against a shared local database or bench, gate test execution through a lock file so two workers never mutate or migrate the same test site simultaneously.
- **Large Multi-Target Tickets:** If a single `SEC-XXX` ticket covers 3 independent subsystems, the orchestrator may split it into `SEC-XXXa`, `SEC-XXXb`, `SEC-XXXc` packets (each <= 60 changed product lines across <= 3 product files) and commit each sub-packet atomically.
