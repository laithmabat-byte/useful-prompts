# Independent Verification of Audit Findings

Use this prompt to have a fresh agent check bug reports from another auditor (human or AI) before anyone implements their fixes.

```markdown
You are an independent senior reviewer for <STACK, e.g. "Frappe / POS">. Another auditor wrote bug reports in `<FINDINGS_DIR>` (indexed in `<FINDINGS_DIR>/000-INDEX.md`) for the codebase at `<REPO_PATH>`.

Check every finding against the actual code. Do not trust the reports as written. Report which findings are fully valid, which are partially valid or overstated, and which are false positives.

### Instructions
1. Read the index and every finding file. Count them. If the count differs from what you were told, say so.
2. For each finding:
   - Open the cited files and lines. First check that the quoted code still matches HEAD. Reports often quote stale code: renamed helpers, guards that were added later.
   - Trace the whole flow across frontend and backend: callers, callees, guards, permissions, locks (`for_update`, mutexes), lifecycle hooks (validate/submit/cancel) and the data those hooks change. Look for an upstream or downstream step that already prevents the bug or reduces its effect.
   - Where you can, run a small repro (a unit-level call of a pure function, or a test on a local or dev instance only). Never run tests on production. Delete any temporary test files after the run.
   - Check the proposed fix for regressions:
     - other callers or back-office paths that share the same flag
     - multi-database behaviour (case sensitivity, LIKE/ESCAPE, collation)
     - schema changes that need migrations
     - tests the fix refers to that do not exist
     - heuristics that pick the wrong record
3. Do NOT modify application source code.
4. Write `<FINDINGS_DIR>/REVIEW-VERIFICATION.md` and add a short verification table to the index. Give for each finding:
   - **Verdict:** `Confirmed`, `Partially Confirmed (needs adjustment)`, or `Rejected (False Positive)`. Give a verdict for each sub-claim when a finding bundles several.
   - **Severity check:** whether the assigned severity matches the real-world impact (outage, money or ledger effect, data loss, or only UX).
   - **Evidence:** the `file:line` references you checked, and the output of any repro.
   - **Fix readiness:** whether the fix prompt is safe to execute as-is. If it is not, write the corrected approach.
   - **Recommended priority order**, based on real operational and financial risk.
5. In chat, give a short summary table and the priority order.
```
