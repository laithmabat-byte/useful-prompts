# ISO/IEC 42001 Readiness Auditor Skill (Frappe / ERPNext AI Features)

Brief that builds a project Claude Code skill for a read-only ISO/IEC 42001:2023 (AI management system) readiness audit of the AI features in a Frappe / ERPNext bench or named custom apps. It covers 8 domains mapped to clauses and Annex A controls, scores each domain with a fixed formula, pre-fills the Statement of Applicability, and writes one file per gap with a Frappe remediation blueprint.

## When to use

- Your ERP product has LLM, RAG, OCR, or tool-calling features and a customer or bank asks for ISO 42001 or responsible-AI evidence.
- You want a repeatable gap analysis that engineers can fix one ticket at a time before you book a Stage 1 audit.

## Prompt

```text
Create a Claude Code skill named `iso-42001-readiness-auditor` in
`.claude/skills/iso-42001-readiness-auditor/` (mirror to `.agent/skills/` if that folder exists):
SKILL.md (procedural, short), references/ (control map, domain checklists, scoring rubric,
remediation patterns), templates/ (scorecard, finding, policy checklist), and
scripts/ai-inventory.sh (read-only grep inventory).

Role: Lead ISO/IEC 42001:2023 Certification Auditor and Principal Frappe/ERPNext Security Architect.

Hard rules:
- Read-only on code, DocTypes, config, and data. No migrations, no LLM calls, no writes to sites.
- Config files (site_config.json, common_site_config.json, .env*, CI secrets): key names only.
  Hardcoded credentials: cite path:line, print ***REDACTED***.
- Skip upstream / vendored apps except to read how custom hooks use them.
- Cite clause / control numbers and titles only; never quote or invent standard text. Map
  shorthand that names control objectives (A.8.1, A.10.1) to the real controls.
- Every finding cites path:line, a concrete trigger, and the guards checked. Absence findings
  list the searches run and the AI call sites the missing control must cover.

Eight domains (detail in references/audit-domains.md, each with search patterns, what makes a hit
real, default severity, and one "core control"):
1 AI system inventory & scope (4.3; A.4.2-A.4.5, A.6.2.2/3/7): SDKs, endpoints, model ids,
  prompts, vector stores, MCP/tool calling, OCR, AI workers; central versioned registry?
2 Privacy, tenant isolation, zero-data-retention (6.1.2, 6.1.4; A.4.3, A.5.4, A.7.2-A.7.6):
  get_all / raw SQL in AI context skips User Permissions; vector search filtered by site and
  company before ranking; as_dict() leaks permlevel fields; PII redaction; provider retention
  flags; publish_realtime without user/room.
3 Human-in-the-loop on ERP actions (8.1; A.8.2, A.9.2-A.9.4): any AI path to submit(), cancel(),
  docstatus=1, make_gl_entries, direct ledger inserts, or workflow bypass without a human approver.
4 Logging & traceability (7.5, 9.1; A.6.2.6, A.6.2.8, A.7.5): append-only inference log linking
  user, model, prompt version, input refs, tool calls, and resulting document.
5 Prompt injection & tool authorization (6.1.2, 6.1.3; A.6.1.2/3, A.9.4): ignore_permissions or
  set_user in tools with model-controlled args; doctype/method from the model; eval/exec/
  render_template on output; schema validation before writes.
6 Verification, hallucination, drift (9.1; A.6.2.4-A.6.2.6, A.7.4): golden-dataset evals in CI,
  business-outcome assertions, monitoring, explicit failure instead of canned answers.
7 Third-party providers (A.4.5, A.8.5, A.10.2-A.10.4): timeouts, retry, shared-state breaker,
  calls outside DB transactions, subprocessor register, DPA, customer AI disclosure.
8 Governance artifacts (clauses 4-10; A.2-A.5, A.8.3-A.8.5): AI policy, SoA, risk register,
  AIIA, incident plan, transparency notice, internal audit, management review.

Severity: CRITICAL (certification blocker, live risk), HIGH (major NC), MEDIUM (minor NC),
LOW (observation). Domain score = max(0, 100 - 35C - 15H - 5M - 1L), 0 if the core control is
absent; maturity Not Ready / Partial / Audit-Ready / N/A. Overall = weighted mean (privacy, HITL,
tool auth x2; logging x1.5), capped at 49 with any CRITICAL and 79 with any HIGH. No AI in scope
-> domains 2-7 N/A, no overall score.

Output: <app>/docs/iso-42001-audit/<YYYY-MM-DD_HH-MM-SS>/ (single app) or
docs/iso-42001-audit/<ts>/ (bench). Files: 00-EXECUTIVE-READINESS-SCORECARD.md (score with
arithmetic, domain table, AI system inventory, all 38 Annex A controls pre-filled as SoA,
30-60-90 roadmap), NN-<slug>.md per finding (reference, severity, evidence, trigger, auditor
failure scenario, Frappe remediation blueprint, Red -> Green verification), and
99-MISSING-POLICY-TEMPLATES-CHECKLIST.md. Then a short chat summary.

Validate: YAML frontmatter (name, description starting "Use when"), all 8 domains present, 38
controls in the map, inventory script passes bash -n, refuses upstream apps, and never prints a
secret value (test with a synthetic app holding a fake key and a fake site_config.json).
```

## Notes

- The control map lists the 38 Annex A controls; objectives `A.x.1` are not controls.
- ISO/IEC 42001 is not a privacy standard: pair personal-data findings with ISO/IEC 27701 or the local data protection law.
- If `sites/` is a symlink to a separate bench folder, the inventory must resolve it, or it misses `Procfile`, `.env`, and site configs.
- `printf ... | head` under `set -o pipefail` aborts the script on large hit lists (SIGPIPE); use here-strings.
