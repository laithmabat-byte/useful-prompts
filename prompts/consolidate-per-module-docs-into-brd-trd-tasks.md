# Consolidate Per-Module Docs into BRD / TRD / TASKS

Use this when a repository has many modules (apps, packages, services), each with its own `docs/` folder, and those folders have drifted: milestone files, task-per-file folders, skip ledgers, audit reports, readiness checklists, and playbooks, each in a different shape. The goal is the same four files in every module, with closed work reduced to one line each and only open work kept in detail.

## How to run it

1. **Scope first.** List every `docs/` folder. Separate the ones you own from vendored or upstream code, and touch only yours.
2. **Back up anything git cannot restore.** Untracked folders and files with uncommitted edits are lost for good after `rm`. Copy them somewhere durable before you dispatch agents.
3. **Write one shared template file** (below). Every agent reads the same file, so the output stays uniform.
4. **Dispatch one subagent per docs folder, in parallel.** Each agent edits only its own folder. External references stay with the parent.
5. **The parent fixes external references** (READMEs, agent rule files, code comments, manifests) after all agents finish. Then it runs a relative-link checker over the new docs.

## Shared template (save as a file and point every agent at it)

```text
docs/
  README.md   index + status-at-a-glance table (milestone | title | status | open tasks)
  BRD.md      1 Purpose · 2 Scope (in / out) · 3 Users and roles · 4 Business requirements table
              · 5 Milestones (status, outcome, requirement IDs, one-line "Delivered" list, open task IDs,
              acceptance) · 6 Competitive positioning (optional) · 7 Open decisions and risks
  TRD.md      1 Architecture / package layout · 2 Boundaries and dependencies · 3 Third-party libraries
              · 4 Technical requirements and invariants table · 5 Interfaces · 6 Verification gates
  TASKS.md    open tasks only: summary table + one section each (why, scope, blockers, done-when)
  runbooks/   optional, for operational procedures only
```

- IDs: `M<NN>` milestones (keep existing numbers, map "Wave N" to `M<NN>`), `BR-<CODE>-<NNN>`, `TR-<CODE>-<NNN>`, `T-<CODE>-<NNN>`. Keep source IDs in brackets: `T-PM-004 [R4-03]`.
- Status words: milestones and requirements use `Delivered | In progress | Planned | Skipped | Unverified`. Tasks use `Open | Blocked | Unverified`.

## Per-folder agent brief

```text
You are restructuring ONE docs folder: <path> (module code <CODE>).
Read the shared template at <template path> first. Other agents are doing the same for other
modules, so do not deviate from file names, headings, ID scheme, or status vocabulary.

Goal:
1. Clear up closed tasks: delete their detail and keep ONE line per closed task under its
   milestone's "Delivered" list.
2. Consolidate milestones and requirements into a single BRD.md and a single TRD.md, with open
   tasks in TASKS.md, linked to milestones and requirement IDs.

Closed vs open:
- Closed = the source says done/shipped/verified, with no unresolved follow-up.
- Open = skipped items, unresolved audit gaps, planned or in-progress work, explicit follow-ups.
  Keep their concrete detail (files, signatures, prerequisites, tests).
- Unclear = Unverified. Never mark Delivered without evidence. You may check `git log` or whether
  a named file exists. Do not audit code.

Content rules:
- Keep every still-relevant requirement, invariant, boundary and open decision. Invent nothing.
- Drop text that only repeats repo-wide agent rules, and link to the root rules file instead.
- Write in Simplified Technical English.

Hard constraints:
- Edit only files inside <path>. No state-changing git commands.
- End state: only README.md, BRD.md, TRD.md, TASKS.md (and runbooks/ if needed).

Final report (short): files deleted and created, line counts before and after, status counts,
every Unverified item and why, judgment calls, and a map from each old section or path to its
new file and section, so the parent can fix external references.
```

## Lessons

- A pathspec such as `git status -- 'apps/x*/docs'` hides untracked parent folders. Use `git status --untracked-files=all` and `git ls-files` per module before you trust "the docs are clean".
- Ask each agent for the old-section-to-new-section map. Code comments and manifests often cite "Section 9" or "§3.3", and those references break silently.
- Spec-only modules grow when they are converted into tables. That is expected. The big reduction comes from modules with many closed tasks.
- Agents find real drift (conflicting counts, undocumented shipped work, stale paths). Have them record it under "Open decisions", not fix it silently.
