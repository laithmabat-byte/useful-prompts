# Many-App Frappe Bench to a Small Server Prompt

A brief for an AI coding agent. The agent deploys a bench of many Frappe apps from a laptop to one small
Linux server. The laptop holds the working bench. The agent ships the code and the built assets, not the
build tree. It starts the services, and it proves the site works over HTTP and over the public address.

---

## Copy-Paste Prompt

````markdown
ROLE
You deploy a working Frappe bench from a laptop to one server. You change nothing on the laptop.

INPUTS
- BENCH_DIR: the working bench on the laptop. Its apps are built, and `sites/apps.txt` lists them.
- SERVER: `user@address` with key login and passwordless sudo.
- SITE: the site name, and ALIASES: other host names that serve the same site. Use only names the user gave.

RULES
- Look before you delete or change. Take an inventory of the server first.
- Do not print secrets. Source the secrets file inside the remote shell. Put no password on a command line
  or in a log. Send a password to a remote process through stdin.
- Do not edit upstream source. If a defect forces a change, make the smallest change, record it in a
  `DEVIATIONS.md` on the server, and tell the user.
- Run long jobs on the server, detached, with a log. Watch the log from the laptop.
- Do not change DNS or the CDN. Tell the user which records to change.

STEPS
1. Measure first. Print the size of the apps without `node_modules` and `.git`, the free RAM and disk of the
   server, and the memory of one web worker on the laptop. Stop and ask if the apps cannot fit.
2. Check the server: OS, Python, compiler, libraries, firewall, services, listening ports, and every process of
   the service user. A daemon that an earlier deployment started by hand outlives its systemd units.
3. Ship the code. Send each app of `sites/apps.txt` as a tar stream. Exclude `node_modules`, `.git`,
   `__pycache__`, `*.pyc` and `*.egg-info`. The built assets are inside the apps (`public/dist`). Also send
   `sites/assets/assets.json` and `assets-rtl.json`. Do not send the Python env: it is not portable.
4. Build the env on the server.
   - Freeze the laptop env with `uv pip freeze`. Drop the editable lines and the git lines. Use the result as a
     constraints file, with the override file of the bench.
   - Install every app editable in one `uv pip install`. Run `uv pip check`. The only conflicts must be the ones
     the overrides cause.
   - For the realtime server install only `socket.io` and `@redis/client` with npm, in a temporary folder.
     Move that `node_modules` into the frappe app.
5. Link the assets. The links in `sites/assets` point to laptop paths. On the server, from `sites/`, run
   `frappe.init("", sites_path=".")`, then `frappe.bundler.setup()`, then `frappe.bundler.make_asset_dirs()`.
   Remove the `assets.json` entries whose file is missing: they belong to apps that you did not ship.
6. Make the site. Write `common_site_config.json`. Create the site, install the apps in the order of the laptop
   site, and run `migrate`. Run the setup wizard from a script, with the password in the environment.
   Install an app that creates tree roots (for example `education`) after the wizard.
7. Make the services as systemd units: web, worker, scheduler, realtime, and the flow daemon with
   `flow_server_manager` set to `supervisor` and `flow-server serve` as the command. Size the web workers for
   the RAM. Install Chromium with `setup-chrome`. Install the system libraries it lists in `deb.deps`.
8. Write one nginx vhost. The host name picks the site, and each alias goes in a `map`. Behind a CDN, take the
   scheme and the client address from the headers.
9. Start the web and realtime units. Check that the site is clean. Then start the worker, and watch the
   database for several minutes. Then start the scheduler, and watch again. A clean site has one company, one
   fiscal year, no customers, and no user named `test*@example.com`.
10. Prove it. Over `127.0.0.1` with a `Host` header: `/api/method/ping`, the login page, a login from a script,
    the number of apps the site reports, a socket.io handshake, and the flow daemon's `healthz`. Then prove
    the public address. Use a browser User-Agent and a cache-busting query string. Then print RAM, swap and disk.
11. Report: what runs, the memory numbers, every change to upstream source, what the user must change in DNS or
    the CDN, and where the secrets are.

OUTPUT
- A final message that stands alone: the address, how to log in, the memory numbers, the deviations, and the
  DNS records the user must add.
````

## Traps seen in practice

A run in 2026-11 with 37 apps on a server with 2 vCPU, 3.8 GB RAM and 38 GB disk.

- The bench was 47 GB. `node_modules` took 12 GB and the git history 5 GB. The code and the built assets took
  1.4 GB.
- The symlinks in `sites/assets` pointed to laptop paths. `assets.json` also named a bundle of an app that
  had been removed from the bench.
- A command such as `ssh host 'cd x && cmd &'` keeps the SSH channel open until `cmd` ends. Put
  `setsid nohup cmd > log 2>&1 < /dev/null &` on its own line, and write the process id to a file.
- The flow daemon of the old deployment ran for 14 hours after its units were removed. It held 326 MB of RAM.
- A Cloudflare Pages custom domain beat the DNS record that the user added. The old site kept answering until
  the user removed the domain from the Pages project. A cache-busting query string still got a `HIT`.
- Cloudflare answered a Python script with error 1010 (Browser Integrity Check). A browser User-Agent passed.
- Ubuntu 26.04 renamed many libraries with a `t64` suffix. Map each name with `apt-cache policy`. One missing
  name makes `apt-get install` stop for all names.
- `frappe setup-chrome` printed an error after the download finished. The browser had no libraries, so it did
  not start. `ldd` named them, and `deb.deps` listed the packages.
- A production module (`education/billing.py`) imported a test module of ERPNext. That test module builds a full
  test dataset when it is imported: 25 companies, 40 fiscal years, and test users with fixed passwords. The
  worker job `frappe.api.discovery.build_cache` imports every module that has a whitelisted function, so the
  worker made the data about 20 seconds after it started. No web request caused it. Find such a cause with a
  trap on `Document.insert` that writes the call stack, and run the job through `execute_job`. The test users
  were reachable from the internet until they were disabled. One changed import line fixed it.
- The password the user needed was in the server's secrets file. Show it once, and use only lowercase letters
  and digits without look-alikes (`l`, `1`, `o`, `0`, `i`).
