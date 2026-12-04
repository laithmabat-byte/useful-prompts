# Domain Business Fidelity Auditor Skill (Frappe / ERPNext, One Root Report)

Brief that builds a project Claude Code skill for a read-only audit of Frappe / ERPNext custom apps for **domain business fidelity**: code that breaks real ERP accounting, tax, inventory, valuation, lifecycle, or cross-module rules. All findings go into one ranked Markdown file at the project root, overwritten on each run.

## When to use

- Custom apps post GL, stock, tax, or e-invoice values and you want an accountant's and controller's read of the code before release.
- You need one consolidated, triaged report (blockers first) instead of one ticket file per issue.

## Prompt

```text
Create a Claude Code skill named `domain-business-fidelity-auditor` in
`.claude/skills/domain-business-fidelity-auditor/` (mirror by symlink to `.agents/skills/` if
that folder exists). Keep SKILL.md short and procedural, with frontmatter `name` and a
third-person `description` that says what it does and when to use it. Put depth in:
references/domain-fidelity-checklist.md (per-area rules, search patterns, red patterns,
false-positive filters), references/disposition-severity-rubric.md (evidence gates, severity,
disposition, ranking), templates/<report>_template.md, and scripts/check_<report>.py.

Role: Principal ERP Domain & Business Fidelity Auditor.

Hard rules:
- Read-only. No edits to code, DocType JSON, fixtures, config, or upstream apps. No migrate,
  patches, test suites, or writes. At most one SELECT on a dev/test site to settle a setting.
- Upstream apps (frappe, erpnext, and any locked vendored app) are reference only, read to
  confirm the contract a custom hook relies on. Fixes go in the custom app via legal hooks.
- Scope: a named custom app with optional module/DocType/path filter; with no target, every
  custom app (exclude upstream by lock file or publisher). Upstream named as target: ask.
- Evidence gates: path:line + symbol, a named business rule with its source, a concrete
  trigger on a reachable path, the upstream guard checked, and the concrete distortion with
  a worked numeric example. Drop anything that fails a gate.

Four domain areas: Accounting & Tax (balance, debit/credit direction, precision and rounding
method, exchange rates, inclusive/compound tax, withholding, e-invoice values and ISO codes,
credit limits, period close and frozen dates, outstanding ownership); Inventory & Valuation
(stock in/out sign, stock_qty vs qty, UOM factors, batch/serial/expiry, negative stock under
lock, valuation and return rates, perpetual GL vs SLE, backdating, reservations); Document
Lifecycle (submit/cancel/amend symmetry, downstream blocks upstream cancel, partial vs full
states, allow_on_submit money fields, overrides without stored approval); Cross-Module
Consistency (one figure computed in several places that disagree, reports ignoring
cancelled/draft/returns/currency, duplicate flows on retry, jobs reading uncommitted state).

Method: resolve scope and record date, commit, branch; build a "write map" of every submit,
cancel, override, mutation, and job and what it writes; audit the four areas end to end;
confirm, dedupe by root cause, classify, rank.

Report: one file `<project_root>/DOMAIN_BUSINESS_FIDELITY_AUDIT.md`, overwritten whole.
Header: scan metadata and scope boundaries, Disposition x Severity counts, counts by area,
triage table (BLOCKER first CRITICAL->LOW, then NON-BLOCKER CRITICAL->LOW), IDs DBF-001..
in that order. Each finding: ID & title, Disposition (BLOCKER|NON-BLOCKER), Severity
(CRITICAL|HIGH|MEDIUM|LOW), Domain Area, Code & Domain Pointers (path:line, DocTypes,
hooks/methods, call chain, upstream contract), Domain Fidelity Violation & Impact,
Remediation Guidance, Verification Cases. Zero findings still writes the file with PASS.

The checker script fails on missing sections or parts, no path:line pointer, bad labels,
wrong order, non-sequential IDs, counts that do not match, and template placeholders left
in prose (take them from the template, skip code fences). It warns on report copies
outside the root.

After writing the skill, test it: run the checker on the raw template (must fail), a filled
sample (must pass), and broken samples (wrong order, wrong counts, missing pointer). Then give
a fresh subagent the skill and 10-12 edge scenarios (no target, upstream target, small GL
imbalance through make_gl_entries, direct GL insert in dead code, report-only distortion, one
root cause in several apps, tax value sent to an authority, stale report copies, zero
findings, subagent lead without a line, reading a site setting, a code excerpt with angle
brackets). Verify every framework fact it disputes against the installed version, and fix
each gap.
```
