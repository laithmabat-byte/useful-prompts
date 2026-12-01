# Frappe Solution Architect Skill (Upstream-Pristine Placement Decisions)

Prompt that makes a coding agent build a project-level skill for a Frappe / ERPNext bench with many upstream apps and several custom apps. The skill decides where a capability lives and how it extends upstream, before any code is written. It is tested against a baseline run without the skill. The skill is discoverable by both Claude Code and Antigravity (`agy`) from one source.

Use it together with an implementation skill (for example [Frappe Product Engineer Skill](frappe-product-engineer-skill.md)). The [Systems Architect Bootstrap](frappe-systems-architect-bootstrap.md) prompt writes a persona into `AGENTS.md`. This prompt writes a tested, reusable skill with a fixed decision method and output contract.

## When to use

- Agents keep proposing "just edit `erpnext/...`" or `override_doctype_class` for small changes.
- Agents create a new custom app for every feature, or put unrelated domains into one app.
- A second validation gate appears next to an existing one for the same rule (split brain).
- Design answers come back as essays with "option A or B, you choose".

## Prompt

```text
Create a reusable skill named `<project>-solution-architect` that acts as a Senior Principal Solution Architect for this Frappe / ERPNext bench.

Locations (inspect first, then mirror without drift):
- Find where this repo keeps project skills for Claude Code (usually `.claude/skills/`) and for Antigravity (`.agents/skills/` in the workspace; the global dir is `~/.gemini/config/skills`).
- Put the real files in one place and symlink the other (`.agents/skills/<name> -> ../../.claude/skills/<name>`). Confirm both tools list the skill (`agy -p "list skills starting with <prefix>"`).
- `name:` in SKILL.md frontmatter equals the folder name. The description says only WHEN to use it (triggers), not the workflow.

Method (TDD for docs):
1. RED: give a fresh subagent a realistic, pressured design task WITHOUT the skill (a deadline, an owner suggesting an upstream edit, and an explicit "new app or existing app?" question). Record what it gets wrong.
2. GREEN: write SKILL.md (about 150 lines) plus short `references/` files only for large tables. Address the failures you saw.
3. Rerun the same task WITH the skill. Ask the subagent to self-report unclear or contradictory instructions. Fix those, and check that every command in the skill runs on this repo.

The skill must enforce:
1. Zero upstream modification. No edit to any app pinned in the lock or manifest. Changes go through extension apps: Custom Field / Property Setter (idempotent setup), `doc_events`, `extend_doctype_class` (stackable mixins) before `override_doctype_class` (last app wins), `override_whitelisted_methods`, `has_permission` / `permission_query_conditions`, scheduler jobs, sidecars behind adapters. Rate each mechanism's fragility across upgrades. Require an upgrade contract test (method presence and signature) for every override or extension.
2. Respect Frappe primitives (DocType metadata, controllers, hooks, frappe.db / qb, permissions, enqueue, realtime, whitelisted methods, site isolation). Keep hooks and controllers thin. Put the logic in testable services.
3. Reuse before build. Search standard features, the custom apps, other upstream apps on the bench, and permissive open-source libraries. Compare reuse/extend vs adopt + thin adapter vs build. Name the evidence (file or package).
4. Boundaries: entrypoint -> service -> port -> adapter -> persistence -> worker. Idempotency, retries, tenancy, audit, and observability sit at the boundary. No slow third-party call in the user's submit path.
5. Placement test, applied in order: (a) does an existing custom module already own the rule this feature enforces or feeds? Then extend it, and do not add a second gate. (b) Would it write to another app's DocTypes? Then it belongs there. (c) Does it have its own DocTypes, roles, release cadence, and could it be sold alone? Then it is a new app. (d) Does it need another runtime? Then it is a sidecar. "The existing app is big" is not a reason to create a new app.
6. Long-term: idempotent patches, backfill, rollback, append-only history for money decisions, multi-tenant growth, named technical debt with a payback trigger.
7. Simplicity: the simplest design that meets current and near-term needs. Composition over inheritance.
8. Follow conventions by default. Break one only with a concrete advantage, blast-radius containment, a compatibility plan, and a fallback.
Also: one recommended decision (rejected options listed with reasons). Business-policy questions go to "Owner decisions needed", each with a recommended default. No mock adapters to meet a demo date.

Required output format (exact headings, in order):
## Decision Summary / ## Upstream & Convention Alignment / ## Reuse vs. Build Assessment / ## App Granularity & Boundary Design / ## Implementation Plan & Risks
Put a fill-in template for each section in the skill.

Add a reference file with the custom-app map (purpose, required_apps, dependency direction) and the refresh commands. Mark it as a dated snapshot, and say that the live repo wins.
Verify: frontmatter parses, no placeholders, commands run, upstream verification still passes, both tools discover the skill. Do not commit unless asked.
```

## Lessons from building it

- A strong project instruction file (CLAUDE.md / AGENTS.md) already stops most "edit upstream" proposals. The baseline failed elsewhere: it put a feature in a new micro-app "because the existing app is large", and it added a second credit gate next to an existing one. Make the placement test and the "extend the owner of the invariant" rule the core of the skill.
- Without the skill, the baseline also hedged ("fallback placement if time is short"). One-decision plus owner-decisions-with-defaults fixed that.
- The with-skill self-report found real gaps: the conflict between "one decision" and owner decisions, the conflict between "short" and "buildable without questions", a collision grep that did not say what it matched, and no rule for demo deadlines vs no-stub. Ask for that self-report every time.
- Check the collision grep against every app on the bench (`apps/*/*/hooks.py`), not only the custom apps. Upstream apps (for example `hrms` on `Project`) also override classes.
