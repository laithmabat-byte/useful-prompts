# Audit an LLM agent harness before launch

Use this brief to audit an LLM agent service (the loop that calls a model, runs tools, stores the chat and compacts the context) before production. Split the audit into six slices that run in parallel. Each slice writes one report in the format at the end. Then a lead checks each finding against the code, writes one fix spec, and sends it through review rounds before any code.

## Rules for every slice

- Read only. Do not change code during the audit.
- Every finding gives `file:line`, a concrete failure scenario, and how you checked it: you read the code path, ran a test, or wrote a reproduction. Mark it VERIFIED or SUSPECTED.
- Severity: P0 (wrong data, data loss, security, crash, stuck run), P1 (fix before launch), P2 (cleanup).
- Assume the production model is a small, cheap one. Tool names, descriptions, schemas and the error text that the model gets back matter more than with a large model.
- List what you checked and found correct, one line each, so the lead knows the coverage.

## Slice 1. Loop and tool calling

- What happens at the turn limit. Does the user get an answer, or the run stops with nothing?
- Parallel tool calls: the order of results, and how each result pairs with its call.
- An unknown tool name, invalid JSON arguments, schema validation, a tool exception or timeout. Can the model fix the call from the error text it gets?
- Oversized tool results: the cap and the token cost.
- A tool reply that says "pending" with no timeout, or with a timeout the client chose. Can it park the run for ever?
- A pause for approval, and the resume after it. Cancel during a tool call. A crash between a tool call and its result.
- A model retry after a tool already ran: can the tool run twice?
- Sub-agents: their limits, their cost, and how their errors reach the parent.

## Slice 2. Model layer

- Request building per provider. With budget thinking, check that `budget_tokens` is less than `max_tokens` on every path. Side calls (summary, title, review) often send a smaller `max_tokens` with the chat's thinking settings.
- Catalog caps that a later key silently overrides (`max_tokens` against `max_completion_tokens`).
- Prompt-cache breakpoints on the wire, and the cost if they are missing.
- Streaming: partial tool-call JSON, an interrupted stream, cancellation that frees the connection.
- Retry rules: which errors retry, `Retry-After`, no retry after output already streamed. A timeout on every network call.
- Token accounting, including cache-read and cache-write tokens. Are they counted twice?

## Slice 3. Context, compaction, memory, persistence

- The compaction trigger against the real context window, with room for output and the tool schemas.
- **Does compaction ever summarize tool results that no assistant message has read yet, or the user's newest request?** Test a trailing run of large tool results, a user message sent during the run after those results, and an aborted assistant turn.
- A summary cut off at the output limit and accepted as complete. A failed compaction tried again on every turn. One huge user message that stops compaction for good.
- Thinking blocks bound to the exact history: the history must stay append-only.
- Long-term memory: who writes it, its size caps, isolation per user, and how it enters the prompt. **Does private context baked into a user message reach a reader the chat is shared with?** Check the API, the live stream, stored rows, titles, summaries, deleted-record archives and version history.
- The append-only log: a torn last line after a power loss, a bad UTF-8 tail, and an older version that reads rows a newer version wrote.

## Slice 4. Capability coverage

- List every feature a customer can use: modules, screens, whitelisted APIs.
- List what the agent can see and do: its tools, the discovery tools, the scope guard and the instructions.
- Make a gap matrix: activity, read, create/update/submit, which tool, the gap, its severity.
- Does the scope guard wrongly refuse an in-scope module (for example HR or "sick leave")?
- Does a plain read show an approval card because the read API is not marked read-only?
- Can any write path run with more access than the user has?

## Slice 5. Integration and security

- Does every tool run as the session user, never as an administrator?
- Session ownership checks, callback authentication, and isolation between tenants.
- A sync write tool that outlives the caller's timeout and commits while the model is told it failed. The model then does the write again. Fix it with a deadline that the callee rolls back against. Tell the model that the action "may have run, check before you retry".
- A background job queued before commit, so a rollback does not undo it.
- A child-table read that skips the row restrictions of its parent.
- Patches that existing sites skip: an index made only in `on_doctype_update` when the DocType JSON did not change.
- How full-content logging is switched off.

## Slice 6. LLM contract, duplication, regex safety

- Measure the tokens in the system prompt and the tool schemas.
- The language rule ("reply in the language of the user's own words; codes and numbers do not count").
- Rules that contradict each other, and text that one filter makes confidential while another rule tells the model to say it.
- Duplicate helpers on the two sides of a boundary that have drifted: secret redaction, schema builders, wire constants.
- **Time every regex on 1 MB adversarial inputs.** Look at secret masking, tag stripping, `<think>` and JSON extraction, and HTML stripping. A quadratic pattern that any chat user can reach freezes a shared daemon. A user-controlled header can reach it before login.
- Masking that changes harmless business text: an item code `sk-…`, "Basic Salary", `key=customer`.

## Report format

```
# <slice> audit
## Summary (5 lines max)
## Findings
### <SLICE>-<n>. <title>
- Severity / Status / Where (file:line)
- Problem and failure scenario
- Fix (concrete)
- Test that proves the fix (it must fail before the fix)
## Duplication and refactor candidates
## Things checked and found correct
```
