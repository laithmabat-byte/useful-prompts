# Beads + Git Worktree Stateless Multi-Mode TDD Orchestrator

Reusable 4-stage prompt pack and operational traps for orchestrating frontier planner (`big_brain`) and stateless executor (`executor`) coding-agent CLI sessions backed by **Beads (`bd`)**, **Dolt**, optional **BeadHub (`bdh`)** file locks, **Serena MCP**, and **multi-mode verification** (`unit`, `functional`, `api_db_log`, `ui_playwright`).

---

## Stage 1 (`big_brain`, Read-Only): Brainstorm & Codebase Map

```markdown
Read `{{requirements_path}}` completely. Navigate `{{worktree_path}}` in strictly read-only mode using Serena MCP symbol tools (`get_symbols_overview`, `find_symbol`, `find_referencing_symbols`) and targeted searches before reading full files.

Write `{{codebase_map_path}}` as JSON covering:
- `summary`, `tech_stack`, `entrypoints_and_modules`, `data_and_state`
- `commands` (`unit_test`, `functional_test`, `typecheck`, `lint`, `build`, `api_start`, `ui_e2e`)
- `verification_surfaces` (`unit`, `functional`, `api_db_log`, `ui_playwright`)
- `scope_assessment` (`recommended_strategy: "single_task" | "multi_task"`, `estimated_files_touched`, `has_parallel_disjoint_surfaces`, `rationale`)
- `assumptions_and_decisions` and `risks`
```

---

## Stage 2 (`big_brain`): Adaptive Task-Splitting Gate, Milestone Designs & Wave-Disjoint Beads DAG

```markdown
Using `{{requirements_path}}` and `{{codebase_map_path}}`:
1. Evaluate whether task splitting is needed (`single_task` vs `multi_task`) — never split blindly:
   - Use `single_task` (1 epic `M1` + 1 task) for small, cohesive requirements touching 1–3 tightly coupled files (~250 LOC or less) or whenever splitting would only create serial tasks on the exact same `target_files`.
   - Use `multi_task` only when parallel disjoint `target_files` waves exist, distinct architectural layers (`db` -> `api` -> `ui`) require isolated verification boundaries, or total scope exceeds one safe TDD pass.
2. Create a Beads epic per milestone (`bd create "M1: ..." --type epic`) and write `{{designs_dir}}/M<n>-design.md` (including `## decomposition-decision`).
3. Create right-sized, file-disjoint tasks (`bd create --parent <epic>` + `bd dep add <dependent> <blocker> --type blocks`) so two tasks in the same `bd ready` wave never share `target_files`.
4. Include a fenced `yaml` block in every task description:
   - `target_files`
   - `design_doc_section`
   - `acceptance_criteria`
   - `verification_modes` (`unit`, `functional`, `api_db_log`, and/or `ui_playwright`)
   - `verification_checks` (concrete commands/assertions per mode)
   - `verify_cmd`
```

---

## Stage 3 (`executor`, Stateless Worktree Pipeline per Task)

1. **`verify_task_plan` (fresh process):** Cross-check `{{task_json}}` and `{{milestone_design_path}}` against `{{worktree_path}}` (accounting for prior merged tasks). Update the bead via `bd update` if paths or signatures drifted. Zero source edits.
2. **`tdd_implement` (fresh process):** Execute strict Red -> Green -> Refactor inside `{{target_files}}`. File out-of-scope bugs via `bd create ... --deps discovered-from:{{task_id}}`.
3. **`test_and_verify` (fresh process):** Inspect `git diff`, confirm no skipped/weakened tests or test backdoor endpoints, execute all declared `verification_modes` (`unit`, `functional`, `api_db_log` hitting endpoints + checking DB rows/logs, `ui_playwright` via Playwright MCP), commit, and run `bd close {{task_id}}`.

---

## Operational Traps Caught in Practice

1. **Isolated `.beads` vs. Worker Worktree CWD:** Workers execute inside `<run-dir>/worktrees/worker-<k>`, while run state lives in `<run-dir>/state/.beads`. Always pass `BEADS_DIR=<run-dir>/state/.beads` and `--add-dir <run-dir>` to every worker process.
2. **Actor Ownership on Claims & Closes:** When a worker claims an issue via `bd --actor worker-1 update <id> --claim`, subsequent `bd close <id>` calls fail unless `BEADS_ACTOR=worker-1` is set in the worker environment (or `--force` is passed by the supervisor).
3. **Git Ref File-vs-Directory Collision:** Naming the integration branch `orch/<run-id>` prevents creating task branches `orch/<run-id>/<task-id>` (`refs/heads/orch/<run-id>` cannot be both a file and a directory). Use `orch/<run-id>/integration` and `orch/<run-id>/tasks/<task-id>`.
4. **Custom Escalation Status in Beads:** Register custom freeze statuses during initialization (`bd config set status.custom "needs_architect_review:frozen"`) so `bd ready` automatically excludes escalated tasks while unblocked sibling tasks keep running.
5. **`bd list` Default Filter & Limit:** `bd list` hides closed issues and caps output at 50 rows unless `--all --limit 0` is passed.
6. **Over-Splitting Small Single-File Requirements into Serial Waves:** Instructing the planner to "decompose into small tasks" without an explicit `single_task` vs `multi_task` gate causes frontier models to chop a cohesive 1-file change into `T1 -> T2` on the same `target_files`, doubling cold-start worktree and test-suite overhead with zero parallel gain. Always forbid same-file serial splitting for small requirements.
