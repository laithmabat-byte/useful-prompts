# Audit roadmap milestone status against the code

Use this when a roadmap or requirements doc lists milestones whose status is "unknown" or "unverified", and the repository holds related code. The goal is an honest status per milestone, backed by file paths, plus one open task per partly built milestone.

## Prompt

```text
Read-only audit. Do not edit files.

Source of truth for the plan: <path to the requirements doc>. Each milestone entry lists planned
surfaces (screens, panels, actions) and planned backend work (endpoints, services).

For each milestone in <list of milestone IDs>:
1. Read its entry and list every planned surface and backend responsibility.
2. Find the code that exists today (same name or a clear equivalent). For each piece, check that it
   is wired end to end: navigation or catalog entry -> view or panel -> backend endpoint that does real
   work. Grep the endpoint's import path in the frontend; an endpoint no screen calls is NOT wired.
3. Find the tests that exercise it. Note tests that skip, or that wrap their checks in
   "if <dependency> is installed", because on a test environment without that dependency they prove
   nothing.
4. Assign one status:
   - Delivered: every planned piece exists, is wired, and a test exercises it.
   - In progress: some planned pieces exist and are wired; others are missing.
   - Planned: only navigation entries to generic views or third-party UIs, or nothing.

Output one block per milestone, no other prose:
  <ID> — <name>: <Delivered | In progress | Planned>
  - Shipped: <one line per real feature, with file paths>
  - Missing vs plan: <planned pieces not found, or "none">
  - Tests: <test files, and whether they skip or pass without checks here; or "none">
```

## How to run it well

- Split the milestones across 4 to 6 read-only agents by domain, and run them in parallel.
- Spot-check the "Delivered" ones yourself, plus a sample of the rest, before writing anything down.
- Then write the statuses into the doc, open one task per "In progress" milestone listing its missing
  pieces, and regenerate any summary table from the doc instead of editing it by hand.
- Give the doc change to an independent reviewer with the code, not your conclusions, and ask it to
  spot-check at least ten milestones against the code.
