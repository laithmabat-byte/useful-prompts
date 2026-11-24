# Prove an ASGI Route Does Not Block the Event Loop

Use this for a FastAPI or Starlette app that runs as one process. An `async def` route that calls slow
synchronous work (a subprocess, a database write lock, an HTTP call, a file lock) stops every other
request while it waits: other pages, polling and the login all freeze.

## Prompt

```
Find and fix the routes that block the event loop, and prove the fix with a test.

1. List every `async def` route and async dependency. For each one, list the synchronous calls it makes
   that can take long: subprocess runs, `BEGIN IMMEDIATE` or other lock waits, pushes or network calls,
   file locks, heavy rendering. A plain `def` route is fine: the framework runs it in a thread pool.
2. Fix in one of two ways:
   - Parse the request body in an async dependency (for example
     `FormValues = Annotated[dict, Depends(form_values)]`) and make the route a plain `def`.
   - Or keep the route async and `await run_in_threadpool(...)` the slow call. Include any error page
     that runs slow work again.
3. Write one parametrized test over every slow route:
   - Replace the service function that the route calls with a stub. The stub sets an `entered` event,
     waits on a `release` event (with a timeout), then raises.
   - Use the test client as a context manager (`with client:`). Without it, each request can get its
     own event loop and the test proves nothing.
   - Start the slow request in a thread. Wait for `entered`.
   - In a second thread, request a cheap public endpoint (for example `/healthz`). Join it with a
     timeout of a few seconds.
   - Read the probe's result BEFORE you set `release`. Then set `release` and join both threads.
   - Assert that the probe answered while the slow request was still waiting.
4. Run the test on the old code first (RED: the blocked routes fail) and on the fixed code (GREEN).
   Routes that were already safe pass in both runs: name them in the report.
```

## Notes

- If the route keeps the service function in a dict or a default argument at import time, the stub
  is not called. Look up the function by name at call time, or pass the runner explicitly.
- Catch the stub's exception in the slow-request thread, so the test output stays clean.
- Middleware that does blocking work (for example a session lookup) needs the same treatment.
