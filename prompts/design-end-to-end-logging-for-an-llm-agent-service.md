# Design End-to-End Structured Logging for an LLM Agent Service

Agent brief for a design spec, with no code changes. The spec makes every step of an LLM agent service visible: the app layer gets a request, the agent daemon admits it, the agent loop calls the model and tools, and the result goes back. Fill in the placeholders in `<…>`. The monitor brief [`monitor-structured-llm-agent-logs.md`](monitor-structured-llm-agent-logs.md) reads the logs that this spec defines.

---

Write a LOGGING SPEC only. Do not change code. Write it to `<docs path>/<date>-<service>-logging-design.md` and commit only that file. Other people are editing the code now, so only read it.

The goal: full visibility of every step, for monitoring and tracking, from the moment the service gets a request until it calls the model, and back. Read the real code of each layer and cite `file:function` (not line numbers, because the code changes):
- the app layer: `<API module, session model, daemon client>`;
- the daemon HTTP routes: `<server/routes>`;
- admission, plan or quota checks and catalog reloads: `<files>`;
- the agent loop: turns, model calls, retries, the end of the stream, usage, compaction, auto review, sub-agents;
- tool dispatch: built-in tools, and client tools through the callback to the app, including approvals and confirmations, background tools and the end of the run;
- the usage ledger, quota refusals (402/429) and reloads.

The spec must define:

1. **Trace propagation.** One `trace_id` for each user turn, and span ids. Show how the trace travels:
   - app → daemon: a header such as `X-<Service>-Trace` on every client call, stored on the run;
   - daemon → loop: a context variable that tasks inherit;
   - loop → callbacks to the app: the same header;
   - app tool execution, and background jobs (the enqueue call carries the trace).

   A missing or invalid header starts a new trace. The header is never used for authentication.
2. **A common JSON line schema.** The fields are `ts`, `level`, `event`, `layer`, `tenant`, `user`, `session_id`, `run_id`, `trace_id`, `span_id`, `parent_span_id`, `duration_ms`, `status` and `error`, plus fields for each event.
   - Model calls add the model and route target, `effort`, input, output and cache tokens, `cost`, `ttft_ms`, `finish_reason` and `retries`.
   - Tool calls add the tool name, the call id, the approval state, `args_size` and `result_size`.
3. **An event catalog table:** event name | layer | `file:function` that emits it | fields | level. Cover every step above, with dotted names such as `api.chat.received`, `daemon.run.admitted`, `loop.model.request`, `loop.model.response`, `loop.tool.dispatch`, `callback.tool.execute.start/end`, `ledger.recorded` and `quota.refused`. Never log streaming deltas. Log the whole response once.
4. **Content logging.** Prompts, model text, tool args and tool results go under one `content` key. One switch controls them: `off`, `truncated` (N characters per field, the default) or `full`. Only the operator can set it, never a tenant. Metadata is always logged.
5. **Redaction rules** that apply in every content mode:
   - API keys, `Authorization` headers, callback tokens, per-tenant secrets, password-type fields and search API keys;
   - the pattern `sk-[A-Za-z0-9_-]{10,}`, and `Bearer` values;
   - an exact-match blocklist of the secrets the process has loaded;
   - never the credential file.

   Name one redaction helper for each layer, and call it from the formatter so that callers cannot skip it.
6. **Sinks and rotation.**
   - The daemon writes JSON lines to `<logs>/daemon.jsonl` through a size-rotated handler, and to stdout or journald under a process manager.
   - The app writes JSON through its framework logger.
   - Every file and every rotated file has mode 0600.
   - Say how a line on one side finds the other side's lines by `trace_id`. Give a `jq` example.
7. **Performance.** Logging never blocks the event loop on slow I/O: use a `QueueHandler` with a bounded queue, and a `QueueListener` thread. When the queue is full, drop records and count them. Truncate content at the call site. No log call raises.
8. **A test plan.** For each layer, say what the tests assert:
   - the schema;
   - trace propagation across each hop;
   - the event order for one run with one tool;
   - retry, quota and catalog-reload events;
   - the content modes;
   - no blocking and no raising;
   - the file modes;
   - "no secret ever appears in logs" in `full` mode, including a provider error message that echoes the key.

   Add one end-to-end check on a test environment only: join one turn's lines across both files by `trace_id`.

Before you commit, check every function you cite. A named file or function that does not exist is a defect. Keep the spec tight. Report the commit hash and a 10-line summary, and list each place where the brief's assumptions did not match the code.
