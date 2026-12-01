# Code-Grounded Domain Consultant Skills (one skill per module + a router)

Brief for building a suite of business-consultant agent skills for a product that has many modules
(an ERP, a CRM suite, a vertical SaaS). Each skill lets an agent assess a client against **what the
codebase actually does**, not what the vendor docs say. Works for any large codebase with a module
structure.

## When to use

- You sell or implement a multi-module product and want an agent to run fit-gap assessments,
  discovery workshops and rollout plans.
- Generic "ERP consultant" prompts hallucinate features, ignore plan/entitlement limits and cite
  regulation from memory.

## The brief

```
Build one consultant skill per product module plus one router skill that handles cross-module
assessments. Work in phases, persist every artefact to disk, and keep a PROGRESS.md ledger that a
resumed session reads first.

Phase 1 — Code inventory (one agent per 1–3 modules, in parallel)
- Write a shared brief file first: method, output template, verdict vocabulary
  (E2E / Partial / Stub / Missing / Not offered), and the rule "every entity, field, report and path
  you name must be one you saw in the repo".
- Each agent writes inventory/<module>.md: scope and entitlement, entities, flows and state
  machines, ledger/data handoffs, reports, roles, custom-layer overrides, UI coverage, capability
  verdicts with file:line evidence, known gaps.
- One extra agent writes inventory/_platform-and-context.md: target customers, pricing/plans and
  their limits, features the platform deliberately disables, customization surface, migration
  tooling, install profiles, cross-cutting risks.
- Consolidate into a one-page module map.

Baseline (RED) before writing any skill
- Run 3 realistic client briefs through fresh agents WITHOUT skills (same model, repo access, a
  tool-call cap). Record what they get wrong: invented features, regulation from memory, no shared
  fit-gap scale, plan limits ignored, disabled features relied on, cross-module effects missed,
  "not verified" items that never change between clients. Write baseline/FINDINGS.md with pass
  criteria.

Phase 2–3 — Research + skill per module (one agent per module, start each as soon as its
inventory lands)
- Shared AUTHORING-SPEC.md: inputs to read, grounding rules (cite paths; mark upstream vs custom
  layer; never present Partial/Missing as available; regulation needs source + "as of" date),
  research dossier sections (flows with ledger patterns, 20+ production edge cases, consulting
  procedure, regional notes, benchmarks, sources), skill layout
  (SKILL.md ≤ 300 lines + references/flows-and-edge-cases.md, business-discovery-playbook.md,
  codebase-mapping.md), required SKILL.md sections in order, shared vocabularies
  (Fit / Config / Customization S-M-L / Workaround / Out-of-Scope × Critical / High / Medium / Low),
  and a 5-part response contract (verdict table, what will go wrong, decisions, open questions,
  next step).
- Frontmatter description = triggering conditions only ("Use when ..."), never a workflow summary.
- Agents write the dossier first (persisted state), then the skill; they do not edit the shared
  progress ledger (the orchestrator does).

Router skill
- Routing table (client signal → module skill), engagement procedure (intake → scope by plan,
  country and disabled features → module deep dives → cross-module handoff walk → deliverables →
  phased rollout), platform facts that change most verdicts, executive deliverable templates
  (gap register, risk register, rollout waves with entry/exit criteria).

Phase 4 — Verification
- Script: every backticked repo path exists; every Title Case backticked name resolves to a real
  entity (list the rest for human review).
- GREEN: rerun the baseline briefs with the skill loaded; compare tool calls, tokens, taxonomy use,
  plan checks, "not verified" counts, handoffs, UAT proofs against the pass criteria.
- Independent auditor agent (did not write any skill): spot-check 30+ behavioural claims against
  the cited code (CONFIRMED / WRONG / OVERSTATED), cross-skill contradictions, trigger overlaps,
  contract compliance, hallucination sweep, prioritized fix list. Apply fixes, verify the
  surprising ones yourself, rerun the script.
- Stamp each skill with the commit it was verified against, so drift is one git log away.
- Final report: skills and how to invoke them, key codebase findings, top cross-module risks,
  what is still unverified.
```

## Lessons

- The baseline agent is usually honest and careful; the skills' value is consistency, plan and
  disabled-feature awareness, sourced regulation, and pre-answered edge cases — not "be accurate".
- Skills do not cut token use much (reading the skill costs tokens); they cut tool calls and buy
  depth. Keep SKILL.md short and push detail to references.
- Agents that re-verify inventory claims find real corrections (defaults that are strict, not off;
  wrong divisor; facts that changed mid-run). Propagate each correction to every skill and the
  router the same hour.
- Code changes during a long run make facts stale. Check `git log` on the apps a skill cites before
  finalizing, and stamp the commit.
- Verify every "the product has a defect" claim yourself before it goes in a report.
