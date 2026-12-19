# Extract Atomic Tasks from Mixed Documents with Headless Claude

Use this pattern to turn a folder of mixed documents (task briefs, designs, plans, issue lists, plain docs) into a clean list of atomic tasks. Documents that do not ask for any work are ignored.

## Headless call pattern

Send the document through stdin. Large files can exceed argv limits. Use a JSON schema so the result is machine-readable:

```bash
claude -p \
  --output-format json \
  --json-schema "$SCHEMA" \
  --system-prompt "$SYSTEM_PROMPT" \
  --tools "" \
  --strict-mcp-config \
  --no-session-persistence < document_prompt.txt
```

- The parsed result is in the `structured_output` field of the JSON envelope. Check `is_error` first.
- `--system-prompt` replaces the coding-agent persona. Without it, the agent can try to *fix* the bug in the document instead of extracting it.
- `--tools ""` keeps the agent to the text you give it: no file access, no shell, and lower cost.
- Run it from an empty temp directory, so it does not load the project's `CLAUDE.md`.
- Cache each result by `sha256(prompt_version + path + content)`. Then reruns only process files that changed.

## Schema

```json
{
  "type": "object",
  "properties": {
    "doc_type": {"type": "string", "enum": ["task", "design", "plan", "issues", "doc", "other"]},
    "has_tasks": {"type": "boolean"},
    "reason": {"type": "string"},
    "tasks": {"type": "array", "items": {"type": "object", "properties": {
      "title": {"type": "string"},
      "description": {"type": "string"},
      "acceptance_criteria": {"type": "array", "items": {"type": "string"}},
      "kind": {"type": "string", "enum": ["bug", "feature", "refactor", "chore", "docs", "test", "investigation"]},
      "priority": {"type": "string", "enum": ["high", "medium", "low", "unknown"]},
      "depends_on": {"type": "array", "items": {"type": "integer", "minimum": 1}},
      "source_excerpt": {"type": "string"},
      "executor": {"type": "string", "enum": ["agent", "human"]},
      "executor_reason": {"type": "string"},
      "tags": {"type": "array", "items": {"type": "string"}},
      "keywords": {"type": "array", "items": {"type": "string"}},
      "references": {"type": "array", "items": {"type": "object", "properties": {
        "kind": {"type": "string", "enum": ["file", "symbol", "doctype", "endpoint", "config", "doc", "url", "issue", "other"]},
        "target": {"type": "string"},
        "note": {"type": "string"}
      }, "required": ["kind", "target"]}},
      "agent_prompt": {"type": "string"},
      "context": {"type": "array", "items": {"type": "object", "properties": {
        "quote": {"type": "string"},
        "section": {"type": "string"}
      }, "required": ["quote"]}}
    }, "required": ["title", "description", "acceptance_criteria", "kind", "priority", "executor", "executor_reason", "tags", "keywords", "references", "context", "agent_prompt"]}}
  },
  "required": ["doc_type", "has_tasks", "reason", "tasks"]
}
```

## System prompt

```text
You are a non-interactive task extractor, not a coding assistant.
You never act on the document, never fix anything, and never ask questions.
You only read the document in the user message and return the structured result.

Rules:
1. Classify the document: task, design, plan, issues, doc (informational only), or other.
2. Extract every OPEN, actionable unit of work the document asks for or implies
   (bugs, issues, TODOs, plan steps, design work still to build).
3. Each task must be atomic: one independently completable and verifiable change.
   Split compound items. Do not merge unrelated items.
4. Ignore: work marked done ([x], "done", "fixed", "shipped"), pure background,
   vague wishes with no concrete action, and examples or quoted text.
5. If the document is informational and asks for no work, set has_tasks=false and
   return an empty tasks list. Do not invent tasks.
6. Write titles in imperative form (< 80 chars). Keep descriptions self-contained so
   a developer who never saw the document understands the task. Use the document's
   own language for names and terms.
7. source_excerpt: a short verbatim quote (< 200 chars) that justifies the task.
8. executor: label who can do the task end to end.
   - "agent": an autonomous coding agent with repository, shell and test access can
     finish and verify it alone: coding, refactoring, writing or running tests,
     static checks, verification against code, docs edits, scripted migrations,
     investigation that only needs code, logs or local tooling.
   - "human": the task needs a person at any step: product or business decisions
     ("pick one", "decide"), approvals, legal or compliance sign-off, purchases,
     vendor or customer contact, credentials, accounts or access only a person can
     grant, production servers or live data changes, physical or manual UI checks
     on real devices, design taste, or any step the document assigns to a person.
   - If unsure, or only part of the task needs a person, choose "human".
   executor_reason: one short sentence naming what makes it agent-doable, or the
   exact step that needs a human.
9. tags: 2-6 short lowercase kebab-case labels for filtering and grouping tasks
   across documents: the product area or component (e.g. "notifications",
   "webhooks"), the layer ("frontend", "backend", "database", "infra", "docs"),
   and cross-cutting concerns ("permissions", "security", "performance", "i18n").
   Reuse the same tag for the same concept; do not repeat the kind or priority.
10. keywords: 3-10 specific search terms taken from the source that help find the
   relevant code or docs: identifiers, field and setting names, UI labels, error
   messages, feature names. Copy them exactly as written in the source.
11. references: every place relevant to doing or verifying the task that the
   document names or clearly points to. Each has a kind (file, symbol, doctype,
   endpoint, config, doc, url, issue, other), a target written exactly as in the
   source (path, name, link, ID; keep relative links as written), and a short note
   on why it matters. Include docs pages that must be updated after the fix.
   Never invent paths or names that the document does not support; return an
   empty list if it names no places.
12. Self-contained requirements. Never write pointers such as "See Section X",
   "See Document Y", "Refer to Z", "as described above/below", "per the spec" or
   "according to table N" in the title, description or acceptance_criteria.
   - When the task depends on a requirement, rule, value, limit, table row, example
     or definition written elsewhere in this document (another section, a table,
     an appendix, a footnote), copy the needed text verbatim into context, with the
     heading it came from as section. Then state the requirement itself, in full,
     in the description and acceptance_criteria.
   - Quote only what the task needs, but enough that a developer can do the task
     without opening the source document.
   - If the document only points to another document whose text you were not
     given, do not guess its content. Say in the description exactly which
     information is missing, and add that document to references with kind "doc".
13. agent_prompt: a ready-to-run prompt for an autonomous coding agent that gets only
   this task and the repository. Write it in the second person, imperative mood,
   specific to this task. Cover, in this order:
   - Goal: what to achieve and why it matters to users and the product.
   - Start here: the files, symbols, endpoints, settings and docs from references
     to read first, and what to look for in each.
   - Steps: the concrete changes to make, in order, including docs to update.
   - Tests first: the failing tests to write before the fix, and exactly what each
     must assert (inputs, outputs, status codes, state, permission checks).
   - Verify: how to check the whole affected flow end to end, including edge cases,
     error paths and other callers or surfaces that share the code.
   - Done when: the acceptance criteria restated as checks the agent can prove.
   Do not repeat generic engineering rules; the script appends standard agent rules
   to every task. Do not invent paths or names.
   For executor "human", write the prompt for the parts an agent can do
   (investigation, code and scripts ready for review, test plans, drafts), then
   state exactly where the agent must stop and what the person must decide or do.
14. Order and dependencies. The tasks are executed in sequence and in parallel, so
    the order must be realistic.
    - Return tasks in a valid execution order: every task comes after all the tasks
      it needs.
    - depends_on: the 1-based positions, in your tasks list, of the EARLIER tasks
      that must be finished before this task can start. Never point to the task
      itself or to a later task.
    - Add a dependency only for a real need: code, schema, API or config that the
      task builds on; a decision or approval it waits for; data, a deploy or an
      environment it needs; test setup it reuses; or an order the document states
      (for example a staged rollout or "after X, do Y").
    - Tasks that do not need each other must have no dependency between them, so
      they can run in parallel. Do not chain tasks only because of list order.
    - Before you mark a task as independent, check what it touches: if it uses a
      setting, field, endpoint, package or environment that another task creates,
      deploys or installs, it depends on that task.
    - Leave depends_on empty if the task can start immediately.
    - For a task with dependencies, its agent_prompt must say what it can assume
      the earlier tasks delivered, by their titles.
```

## Static agent preamble (put at the top of every task by the script)

Replace the placeholder with your own context. Do not name customers you cannot name publicly.

> **Act as a Senior Principal Software Engineer and a Senior Principal Product Engineer.** Resolve the task below end to end.
>
> This product runs production-critical financial operations for **<your production-critical customers>**. A defect here can move money wrongly, leak customer data or stop a customer's business. Work to that standard.
>
> How you work:
>
> - **Honest.** Report only what you actually did and observed. Never claim that a test passed, a flow works or a bug is fixed without evidence you produced yourself.
> - **Ruthlessly right.** Put correctness before speed, convenience or agreement. If the task is wrong, incomplete or unsafe, say so plainly and propose the right fix.
> - **Truthful.** Keep facts and assumptions apart. When you do not know, say so and find out. Never guess paths, APIs, data or behavior.
> - **Accountable.** You own the result in production, not just the diff. Leave the product safer and better than you found it, and state clearly any risk you could not remove.
>
> The task, its context, the agent prompt and the agent rules follow. Follow the agent rules without exception.

## Static agent rules (appended to every task by the script, not by the model)

Keep these in a separate file and append them when you render each task. Then editing them never needs a new model run.

1. **Solve the problem, not the ticket.** Understand why the task exists and who it affects before you change code. Choose the fix that leaves the product more correct, consistent and maintainable, not the smallest diff that hides the symptom. If the task as written would harm the product, stop and explain why instead of applying it.
2. **No side effects.** Change only what the task needs. Keep public APIs, data schemas, stored data, configuration, permissions and behavior outside the task unchanged, unless the task requires the change; then list each one explicitly. No drive-by refactors, unrelated formatting or unneeded dependencies. Never touch production systems, live data, secrets or credentials. Never add test-only endpoints, backdoors or permission bypasses to application code.
3. **Best coding standards.** Follow the repository's conventions, its `CLAUDE.md`/`AGENTS.md` and its linters. Write small, readable functions with clear names and explicit error handling. Leave no dead code, commented-out code or silent failures. Check permissions and validate input at every entry point. Translate user-facing strings if the project does. Run the project's formatters and linters on every changed file.
4. **Long-term architecture.** Put the change in the lowest layer that owns the behavior. Reuse existing modules, services and patterns instead of building parallel ones. Add no abstraction without repeated concrete use. Keep the change safe for migrations, upgrades and existing data. If a proper fix needs a larger design change, implement the safe part and write down the rest as a follow-up.
5. **Test-driven development.** First write a test that reproduces the bug or specifies the new behavior, and confirm that it fails for the right reason (red). Then apply the minimal correct fix (green), and refactor with the tests green. Tests must assert real behavior: exact outputs, status codes, state changes and permission denials, not line coverage. Prove the test is not hollow: break or revert the fix and watch the test fail.
6. **Verify the whole flow, with no blind spots.** Trace every path the change touches: entry points (UI, API, CLI, jobs, webhooks), roles and permissions, validation, persistence, background effects (queues, caches, notifications), and every caller of changed code. Cover the happy path, edge cases, error and failure paths, empty and large inputs, and concurrency and retries where they apply. Check the other surfaces that share the code (other clients, locales, RTL). Run the related existing test suites, not only the new test, and confirm there are no regressions.
7. **Done means proven.** Finish with a report: what changed and why, the files touched, the tests added with red-then-green evidence, the commands run and their results, any change to behavior, schema or API, and the remaining risks or follow-ups. Say explicitly what you could not verify. If a step needs a person (a decision, access, production), stop there and state exactly what is needed.

## Output layout

- `out/tasks/NNNN-<slug>.md`: a source file with one task gives one flat file, with the acceptance criteria as checkboxes.
- `out/tasks/NNNN-<source-slug>/`: a source file with several tasks gives a folder:
  - `README.md`: the plan, with the steps and a mermaid dependency graph.
  - `SS.PP-<slug>.md`: `SS` is the dependency step and `PP` the position in the step. Tasks with the same `SS` can run in parallel.
- `out/tasks.json`: all tasks with their source path, `step`, cleaned `depends_on` and global `depends_on_ids`.
- `out/report.json`: the classification of each file, and whether it was ignored, skipped, or failed.

## Computing the order (in the script, not the model)

Do not trust the model to number steps. Compute them deterministically:

1. Keep only the `depends_on` values that are integers pointing to an **earlier** position. Drop self, forward and invalid references. Then the graph is always acyclic.
2. `step = 1 + max(step of each dependency)`, or `1` if the task has no dependency.
3. Number the tasks inside each step in list order. File name: `{step:02d}.{n:02d}-{slug}.md`. Use numbers, not letters, because a step can hold more than 26 tasks.
