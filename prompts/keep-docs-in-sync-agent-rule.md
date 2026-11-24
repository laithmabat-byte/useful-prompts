# Keep the docs in sync: agent rule and enforcing test

Use this when you start a new service repository and want coding agents (Claude Code, Codex, and others) to keep its docs correct as the code changes. It has two parts: a `CLAUDE.md` (or `AGENTS.md`) block, and a test that fails when the docs drift.

## Part 1: paste into `CLAUDE.md` / `AGENTS.md`

```markdown
## Keep the docs in sync

The docs are part of the code. A change is not done until its docs are correct.

When you change any of these, update the doc in the same commit:

| You change | Update |
|---|---|
| An environment variable read by the settings loader | `docs/configuration.md` and `.env.example` |
| A field in a message or API contract | `docs/message-contracts.md`, then regenerate the JSON Schemas |
| A database item, key, index, TTL, or capacity | `docs/data-model.md` |
| A cloud resource, name, alarm, or IAM policy | `docs/architecture.md` and `docs/operations.md` |
| A business rule | `docs/architecture.md` |
| A decision with a trade-off | Add a row to `docs/decisions.md` |

Before you commit, run the test suite. The docs-sync test fails when a setting, a schema, or a resource name is missing from the docs.

Write docs in Simplified Technical English: short sentences, active voice, one name for one thing.
```

## Part 2: the enforcing test

Ask the agent to write `tests/unit/test_docs_in_sync.py` with these checks. Adapt the names to the project:

1. Each environment variable that the settings loaders read appears in `docs/configuration.md` and in `.env.example`. Get the list from the loader code (for example, the keys of a required-variables tuple), not from a copy in the test.
2. Each JSON Schema file in `docs/schemas/` equals the schema that the contract models generate now.
3. Each resource name that the infrastructure code makes appears in `docs/architecture.md`.
4. Each decision id used in the design (D1, D2, ...) has a row in `docs/decisions.md`.
5. The agent instruction file still holds the "Keep the docs in sync" section.

## Why it works

A written rule alone drifts. Agents follow it most of the time, and a missed update goes unseen until a human reads the wrong doc. The test turns the cheap, checkable parts of the rule into a failing build, so the agent sees the drift in the same session that made it.
