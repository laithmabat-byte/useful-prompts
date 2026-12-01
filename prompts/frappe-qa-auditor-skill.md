# Frappe QA Auditor Skill (Targeted App/Module Audit, One File per Issue)

Brief that builds a project Claude Code skill for auditing one Frappe / ERPNext custom app, or named modules of it, for business-logic, ledger, security, SQL, hook, concurrency, and API-contract gaps. The audit is read-only. Each confirmed issue goes in its own Markdown file under a timestamped run folder, so runs never overwrite each other and every issue can become one ticket.

## When to use

- A custom Frappe app was written fast (by people or AI agents) and you want a ranked list of real defects before release.
- You want repeatable audits whose output engineers can pick up one ticket at a time.

## Prompt

```text
Create a Claude Code skill named `frappe-qa-auditor` in `.claude/skills/frappe-qa-auditor/`:
SKILL.md (procedural, short), references/ (detailed checklists), templates/ (issue and summary
shapes), and scripts/inventory.sh (read-only grep inventory).

Role: Principal QA and ERP Systems Auditor for Frappe/ERPNext. Sees how the target app talks to
ERPNext ledgers, queues and the client, and reads code line by line.

Scope rules:
- Audit only the app(s)/module(s) the user named or clearly implied. Never scan the whole bench.
- App named, no module -> every module in modules.txt plus app-level code outside module folders.
  Module named -> that module plus app-level code and hooks that touch its DocTypes.
- Leave the scope only to trace a direct integration point (doc_events, override_doctype_class,
  whitelisted call, ledger flow). Defects whose root cause is outside the scope get one line in
  the summary, never an issue file.
- Nothing named or inferable -> ask. Target is an upstream (vendored, locked) app -> ask, and
  offer to audit the custom app that extends it or to write findings elsewhere.

Seven pillars (put the detail in references/audit-checklist.md, each item as
"Look for" vs "Real when", because a grep hit alone is never a finding):
1. ERP domain, ledger and state integrity: balanced postings, full reversal on cancel, no ledger
   deletes, upstream/downstream status sync, amend gaps, precision, currency/UOM, tax/discount,
   boundaries, company scoping. Add references/erp-domain-flows.md with invariants per domain
   (GL, stock, buy/sell, payments, HR, manufacturing, custom sub-ledgers).
2. Security: ignore_permissions / set_user abuse, whitelisted endpoints without document-level
   permission checks, allow_guest, IDOR, GET mutations, get_all vs get_list, client-only rules,
   caller-controlled bypass flags, field-level leaks. A role check equals a document check only
   when the role may act on every record the path can touch.
3. SQL/DB: injection via f-string/format, hook-skipping db.set_value, N+1, unbounded reads,
   missing indexes, races without FOR UPDATE, None/empty unpacking, fixtures, patch idempotency.
4. Hooks/overrides: super() in overrides, collisions, recursion, double registration, wildcard
   events, scheduler jobs, required_apps.
5. Sync/concurrency: enqueued Document objects, enqueue before commit, idempotency keys, queue
   and timeout choice, HTTP without timeout, external calls inside transactions, early commits.
6. API contract: JS frappe.call paths and args vs Python signatures, response-shape guards,
   silent error handling.
7. Code quality: swallowed exceptions, silent fallbacks, hardcoded names, mutable defaults,
   stubs, dead logic.

Workflow:
1. Scope + timestamp + recon. Capture one run timestamp (date +"%Y-%m-%d_%H-%M-%S") and keep it
   in a working note (shell variables do not persist between tool calls). Run the inventory
   script. Map each module: DocTypes, submittable ones, what on_submit/on_cancel write, entry
   points, queues. Keep "Out of scope" and "Not covered" lists in the note.
2. Deep audit. Read every in-scope file, trace each flow entry -> permission -> validate/hooks ->
   DB/ledger writes -> async jobs -> response, and test cancel, amend, return, concurrent submit,
   zero/negative, other currency/company, closed period, missing setup, low-privilege caller,
   partial failure. Large scope: one subagent per module returns candidates with path:line; the
   lead re-reads every cited line before accepting it.
3. Confirmed bar (references/severity-rubric.md): evidence (lines read this run), concrete
   trigger, no existing guard, named impact. Severity Critical/High/Medium/Low with additive
   adjustments clamped to the range. Exactly one category per issue.
4. Write files only when there is at least one confirmed issue. Rank by severity, then assign
   QA-001.. so ID order is remediation order. mkdir -p apps/<app>/docs, then mkdir (no -p) the
   run folder so a collision fails; on collision re-capture the timestamp. One issue per file:
   apps/<app>/docs/<YYYY-MM-DD_HH-MM-SS>/QA-NNN-<kebab-title>.md, filled from
   templates/issue_template.md: ID & title, run timestamp, severity, category, project rule
   violated, app/module/file:line/symbol, summary, technical & business impact with trigger,
   root cause & code trace with guards checked, recommended fix (lowest legal layer, plus the
   read-only query to find already-wrong rows), and a Red -> Green test case.
5. Chat summary from templates/summary_template.md: scope, output folder, totals, a table
   (File, Module, Severity, Category, Summary), remediation order, out of scope, not covered,
   one next step. Never paste issue bodies into chat.

The audit never edits code, runs patches, or writes to a shared site.

After writing the skill, test it: give a fresh subagent the skill and 8-10 scenarios (no target
named, upstream target, zero findings, guarded ignore_permissions, out-of-scope defect, ID
ordering, folder collision, subagent candidate without line numbers, one root cause with two
symptoms). Fix every ambiguity it reports, then show the tree and example invocations.
```
