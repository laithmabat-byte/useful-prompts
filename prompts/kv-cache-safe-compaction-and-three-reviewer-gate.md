# 4-Zone KV-Cache-Safe Agent Compaction and 3-Reviewer Gate

Use this brief to build a long-running agent runtime with host-pinned domain invariants, hysteresis context compaction, and a three-reviewer gate after every module.

---

## Copy-Paste Prompt

```markdown
Build the agent memory and context compaction engine, then verify every finished module with three fresh read-only reviewers before advancing.

### 1. 4-Zone KV-Cache-Safe Prompt Layout
Assemble every model prompt in four strict zones so state updates never invalidate the prefix cache:
1. **Zone 0 (Frozen Prefix)**: Canonical role instructions and deterministically sorted, compact JSON tool schemas. Never place timestamps, request IDs, or mutable facts in Zone 0.
2. **Zone 1 (Episodic Checkpoint)**: Structured summary of folded older turns. Mutate Zone 1 only when Stage 2 compaction fires.
3. **Zone 2 (Append-Only Trajectory)**: Recent user, assistant, and tool turns.
4. **Zone 3 (Ephemeral Tail Working Memory)**: Host-pinned domain facts rendered at the tail of the prompt.

### 2. Host-Pinned Domain Working Memory
1. Keep exact numerical and state invariants in a host-owned struct with private fields and reducer methods.
2. Use exact fixed-point integer minor units (`i128`) for quantities and money. Never use floating-point math (`f32` or `f64`).
3. Recompute a canonical SHA-256 state hash on every reducer update.
4. Seal immutable safety verdicts so later turns and JSON deserialization cannot erase or overwrite them.

### 3. 3-Stage Hysteresis Compaction (`75% -> 40%`)
1. **Stage 0 (Tool Ingestion)**: Archive every raw tool payload in a tenant-scoped content-addressed artifact store (`(tenant_id, uri)`). Replace inline payloads above `max_inline_tool_tokens` with a compact stub and URI. Extract a one-line diagnostic preview before wrapping error payloads in JSON so masking never truncates the error text.
2. **Stage 1 (Observation Masking at `>= 75%` Budget)**: Mask older tool outputs outside `keep_recent_turns` into reversible URI stubs. Skip pinned tools. Preserve HTTP status, error code, and the one-line diagnostic on failed tool calls (`is_error` or `http_status >= 400`). Stop immediately with zero summarizer calls if token usage drops to `<= 45%`.
3. **Stage 2 (Transactional Episodic Fold to `<= 40%` Budget)**: Compute the candidate checkpoint and fold count without mutating the trajectory. Require at least two foldable turns to avoid single-turn Zone 1 cache thrashing. Verify the working-memory hash and domain invariants before and after the fold, and return a non-panicking `Err` without draining turns if any invariant fails. Keep offloaded artifact URIs visible in the rendered prompt.

### 4. Mandatory 3-Reviewer Gate per Module
After each module passes Red-to-Green TDD and mutation checks, spawn three fresh read-only reviewer subagents in parallel:
1. **Reviewer A — Domain, Math, and State Invariants**: Checks integer overflow (`abs_diff`, `checked_add`), idempotency, state-machine rules, and deserialization tamper resistance.
2. **Reviewer B — Security, Tenant Isolation, and SSRF/Secret Hygiene**: Checks cross-tenant store keys, secret redaction, credential-exfiltration vectors when URLs change, CORS origins, and bounded uploads.
3. **Reviewer C — Cross-Stack Wire Contract and UX Edge Cases**: Compares client and server DTO keys line by line, checks error propagation on HTTP `4xx`/`5xx` responses, verifies date/filter visibility of newly created records, and audits keyboard accessibility.

Resolve all `CRITICAL` and `IMPORTANT` findings with regression tests before moving to the next module.
```

---

## Traps Caught in Practice

1. **Unchecked subtraction overflow**: `(a - b).abs()` on `i128` panics in debug and wraps to negative `i128::MIN` in release, bypassing `> tolerance` checks. Use `a.abs_diff(b)` instead.
2. **Diagnostics lost inside JSON wrappers**: Slicing the first 140 bytes of a Stage-0 JSON stub cuts off inside alphabetical metadata keys before reaching `"preview"`. Store the raw diagnostic line on the turn before JSON wrapping.
3. **Orphaned artifact URIs after Stage 2**: Draining masked turns without rendering their URIs in Zone 1 or Zone 3 hides content-addressed SHA-256 handles from the model.
4. **Global content-addressed artifact keys**: Keying an artifact store by `sha256(bytes)` alone lets Tenant A read Tenant B's payload if the hash is guessed or leaked. Always key by `(tenant_id, uri)`.
5. **Credential exfiltration on endpoint test**: Falling back to a stored API secret when testing a newly edited base URL sends the live secret to an attacker-controlled host. Require re-entering secrets whenever the origin or key changes.
