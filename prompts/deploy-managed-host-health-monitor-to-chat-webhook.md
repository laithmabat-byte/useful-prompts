# Deploy-Managed Host Health Monitor to a Chat Webhook

Build a standalone host health monitor for a small production server (a single VPS running an app, its database and its workers) that posts to a chat webhook (Discord, Slack, or similar). The monitor must keep working exactly when the app's own alerting cannot: when the queue, the cache, or the workers are dead.

## The brief

Write a single-file monitor in the platform's standard library only (Python stdlib, no app framework imports, no third-party packages), installed and scheduled by the existing deploy pipeline, never by hand on the host.

**Checks, every run:**

- Memory used, swap used, CPU busy (sample the counters twice over ~2 seconds), and every real disk mount. A value at or over the limit (default 70%) is a breach.
- Each critical systemd unit (`systemctl is-active`): the app services, the database, the web server. Anything not `active` is a breach.
- New OOM-killer lines in the kernel journal since the last run (`journalctl -k --since <last run>`).
- An end-to-end HTTP ping of the app through the front proxy (catches "proxy answers 502 for a dead backend", which in-app alerting never sees).
- The processes above N% of host memory (default 5%), listed in **every** message for context — not alerted on by themselves.

**Alert policy (keep the channel readable):**

- Any breach posts one message marked clearly as high risk / attention needed.
- The same set of problems re-posts only every few hours (store a fingerprint of the sorted problem list plus a timestamp in a small JSON state file). A changed set posts at once.
- When everything is back under its limits, post one recovery message.
- Once a day, post an all-clear digest with the metrics summary, so silence is distinguishable from a dead monitor.
- Optionally fetch a dead-man's-switch URL (healthchecks.io or similar) on every run: a dead host cannot post to a webhook, the missed heartbeat covers that case.

**Deploy integration (nothing manual on the host):**

- The deploy's remote step uploads the monitor next to itself, copies it to a stable path, and rewrites a single marked crontab entry (e.g. suffix `# <project>-host-health`) idempotently: read `crontab -l`, drop lines with the marker, append the fresh line, write back. Existing unrelated crontab lines survive.
- The webhook URL is a plain key in the app's existing config file on the host, settable with the stack's one-line config command — never committed to the repo.

## Traps this setup hit in practice

1. **Function shadowing in the deploy script.** A deploy script with its own `install()` function silently shadows `install(1)`; `install -m 0755 ...` recursed into the release installer. Use `cp` + `chmod`, or `command install`. A fake-bench test suite for the remote script catches this before production does.
2. **Discord answers 403 to Python urllib's default User-Agent.** The webhook is valid (curl returns 200), but `Python-urllib/3.x` is blocked at the edge. Always set a custom `User-Agent` header when posting with stdlib HTTP clients.
3. **Restricted `/proc` (hidepid).** An unprivileged `ps` may only see the deploy user's own processes, silently hiding the database and journald from the "big processes" list. Try `sudo -n ps` first and fall back to plain `ps`.
4. **Percent formatting in tests.** Asserting on a formatted value (`91.5%` rendered with `:.0f` is `92`) — assert on what the message actually renders.
5. **Chat message limits.** Clip the final message to the platform's limit (Discord: 2000 chars) after assembling it, and keep any code-fence closed after clipping.

## Testing

- Keep parsing (`/proc/meminfo`, `/proc/mounts`, `ps` output, CPU counters) and decisions (breach evaluation, alert/mute/re-alert/recovery/digest, message formatting) as pure functions; unit-test them with fixture strings — including the exact threshold boundary and the message-limit clip.
- If the deploy's remote script has a fake-host test harness, stub `crontab` the same way `systemctl` is stubbed (a shim script that persists to a file), so the suite never touches the developer's real crontab, and assert: entry installed, entry installed once after two deploys, unrelated lines kept.
