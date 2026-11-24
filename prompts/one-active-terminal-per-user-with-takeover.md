# One Active Terminal per User, with Take Over

Use this brief when a web app must allow only one open copy of a screen (a point of sale, a call console, a kiosk) per signed-in user, across tabs and devices. When the user opens it in a second place, the app asks **Take over** or **Exit**. Take over closes the screen in the other place.

## Brief

Build a per-user lock for the screen. Design it first, review it, then build it with tests.

### Server

- Keep one cache key per user (for example Redis) with TTL. The value holds the terminal id, a lease that is new on every claim, the claim time and a hash of the claiming session id. Never store the raw session id: it is a credential.
- Run each operation as one atomic script (Lua in Redis). Do not use a client-side cache between the read and the write.
- `claim(terminal_id, takeover)`: write when the key is missing, holds this id, or takeover is set. Else return `busy` with the holder's claim time.
- On a takeover, write a tombstone for the old id with a long TTL. Without it, the old screen's heartbeat cannot tell "my lock ran out" from "I was taken over and the new owner left", and it quietly takes the lock back.
- `heartbeat(terminal_id)`: return `taken_over` if a tombstone exists or another id holds the key. Refresh the TTL if this id holds it. If the key is missing, claim it and return the new lease.
- `release(terminal_id, lease)`: delete only when both match. A reload's late release then cannot delete the lock that the reloaded page just claimed with the same id.
- On logout, delete the lock only when its session hash matches the session that is logging out. A desk logout on a laptop must not free a tablet's lock.
- Validate ids strictly (full match, exact format), allow POST only, refuse guests, and rate-limit claims per user, because each takeover writes a long-lived key.
- Treat a value that will not decode as missing, so a stray value cannot cause a 500.
- Check that your logger writes at the level you log at in production. Many frameworks default to ERROR outside developer mode.

### Client

- Make the terminal id once per page load, at app start on every route. Store it in `sessionStorage` on `pagehide` (only when the page is not kept in the back-forward cache) and remove it on load and on `pageshow`. A reload keeps its id, and a duplicated tab gets a new one.
- Keep the lock logic in one class with injected transport, timers and page hooks, so node tests drive every state: `idle`, `claiming`, `claimed`, `unclaimed`, `busy`, `closing`, `closed`.
- Nothing starts before the claim answers: no mic, no shortcuts, no data load. If the claim fails (network or 5xx), open the screen as `unclaimed` and retry on the timer. A slow server must not stop work.
- Add a generation counter. Leaving or hiding the page bumps it, and every await checks it. Release a stale claim's lease, but drop a stale heartbeat's answer: its lease may be one that a newer claim by the same id wrote.
- Give every lock request a timeout. A late answer to a timed-out claim is adopted if the page still waits for the lock, else released.
- On `taken_over`, wait (with a cap) for any sale or save in flight. Then report the unsaved work, stop background work, tell the user, and leave the screen. Skip all of it if the page left and came back in the meantime.
- Render the prompt inside the screen's own component, so it closes when the page deactivates. Hide its close button. Block keyboard shortcuts behind it.
- Release on leave and on `pagehide` with a `keepalive` fetch that carries the same headers and JSON body as normal calls.

### Process

Run 3 design review rounds and 3 code review rounds, each with a reviewer who has not seen the earlier rounds. Ask reviewers for `file:line`, a failing input, the fix, and one code change (mutant) the tests would miss. Then run the whole test suite, not only the new tests: import-time side effects and new component fields break older tests that build fake pages.

## Common problems

- `crypto.randomUUID` is missing on plain-HTTP test hosts. Build a UUID v4 from `crypto.getRandomValues`.
- Chrome throttles timers in hidden tabs to about one per minute, and frozen tabs run none. Set the TTL above two heartbeats and above that limit, and accept that a frozen tab loses its lock.
- A keep-alive SPA fires `activated` after `mounted`. Start the screen only in `activated`, or it loads twice.
- Switching between desktop and phone layouts can remount the component. Release in both `deactivated` and `unmounted`.
