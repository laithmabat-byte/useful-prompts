# Many-App Frappe Bench from Upstream Clones Prompt

A brief for an AI coding agent. The agent builds working Frappe benches from local git clones of many
upstream apps. It installs the apps on sites. It proves with a smoke test that each site serves its apps.

The brief is for a set of apps that nobody has run together. Their Python dependencies conflict. Some
apps define the same module name. Some frontend builds fail on upstream source. The method finds these
problems with static analysis first. Then it handles them one at a time and reports each deviation.

The target is Frappe 17 (the `develop` branch). Change the version rules for other releases.

---

## Copy-Paste Prompt

````markdown
ROLE
You build working Frappe benches from local clones of many upstream apps. You do not edit upstream source.

INPUTS
- CLONES: a directory that holds one git clone for each app repository.
- BENCH_DIR: where to create the bench. Use a new directory outside CLONES.
- APPS: the apps to install. Default: every Frappe app in CLONES.

RULES
- Keep CLONES clean. Build in working copies, not in the clones.
- Decide from data. Print the counts before you choose.
- Do not edit upstream source. Record every deviation (a skipped step, a pinned version) and report it.
- Run long jobs in the background with a log. Watch for failures and for a stall.
- Edit a setup script only while it is not running. Bash reads a script while it runs.
- One failed app must not stop the others. Log it, skip the apps that need it, and go on.
- Do not install system packages. Give the user the exact `sudo` command.
- Take a database backup before any test that you expect to roll back. Some code paths call `commit`.

STEPS
1. Check the machine.
   - Read `requires-python` in the `pyproject.toml` of frappe and `engines.node` in its `package.json`.
     Use those versions. The system default Python can be too new.
   - Make sure these work: `uv`, `yarn`, `bench`, and `docker` or `podman`. A `bench` shim can point to a
     deleted environment.
   - Frappe pins `mysqlclient`. It compiles, so it needs `gcc` and the MariaDB connector headers.
   - If a tool is missing, give the user the install command. Do not install it.

2. Scan the clones. Parse the files. Do not run them.
   - An app is a folder that holds `hooks.py` with an `app_name`. Use the folder name as the app name.
     The `app_name` value can differ from it.
   - Read `required_apps` and the `frappe` range under `[tool.bench.frappe-dependencies]`. Flag each app
     whose range excludes the target Frappe version.
   - Read `modules.txt` and the doctype folders of each app.

3. Find what each app needs.
   - An app "needs" another app if it declares it, imports it at module level (use `ast`), or owns a
     child-table doctype that points to it.
   - A lazy import or a Link field is optional. Report it. Do not install for it.
   - Compute the full chain for each app. Print how many apps need 0, 1, 2, or more other apps.

4. Split the apps into benches.
   - Frappe builds one map of module names from every app in `sites/apps.txt`. The map covers the whole
     bench. A site does not narrow it.
   - Redis caches that map. Run `clear-cache` after you change `apps.txt`.
   - If two apps define the same module name, put them in different benches.
   - Give each bench its own Python environment. Frappe derives the bench id from the real path of the
     `frappe` package. Queue names start with the bench id. A shared environment gives two benches the
     same queue names, and their workers then pick up each other's jobs.
   - Leave out these apps: apps that duplicate Frappe core (compare doctype names), apps that exclude the
     target version, and hosting-platform apps.

5. Settle the Python dependencies.
   - Run `uv pip install --dry-run -e <every app> --override overrides.txt`. Repeat until it resolves.
   - Also scan the declared dependencies of all apps. List each package whose ranges do not overlap.
     This finds all direct conflicts in one pass. `uv` reports them one at a time.
   - For each conflict, pin one version in `overrides.txt`. The framework's pin wins. If the framework
     has no pin, the newest pin wins. Write a comment that names the apps.
   - After the install, run `uv pip check`. Report each app that now runs on a version it did not ask for.

6. Create the working copies.
   - Run `git clone --local <clone> apps/<package>` for each app. Git hardlinks the history, so it costs
     almost no disk.
   - Set `origin` to the upstream URL.
   - Write `sites/apps.txt` with `frappe` first. Then list the apps in install order.

7. Start the services.
   - Use one compose file: MariaDB 11.8 and two Redis instances (cache and queue). Bind every port to
     127.0.0.1.
   - Give MariaDB the flags from `frappe_docker/pwd.yml`: utf8mb4, `--skip-character-set-client-handshake`,
     and `--innodb-snapshot-isolation=OFF`.
   - Put a random root password in an `.env` file. Do not put it in the compose file.

8. Configure the bench.
   - In `common_site_config.json` set `db_host` to `127.0.0.1`, the Redis URLs, the web port, and the
     socketio port.
   - Generate the Procfile. Remove the `redis_*` lines, because Redis runs in containers. Remove `watch`
     unless the user develops.

9. Install the node packages.
   - Give each app its own `YARN_CACHE_FOLDER`. Parallel yarn v1 installs corrupt a shared cache.
   - Choose the installer from the lockfile. `yarn.lock`: `yarn install --frozen-lockfile`.
     `package-lock.json`: `npm ci`. No lockfile: `yarn install`.

10. Build the assets.
    - Run `bench build`. Search the log for `yarn build failed for <app>`.
    - If one app fails only its type check (`vue-tsc`), do not edit the app. Build the other apps with
      `bench build --apps`. Build the frontend of that app with `vite build` alone. Report it.
    - Run `bench setup-chrome`. Frappe 17 prints PDFs with Chromium.

11. Create the sites and install the apps.
    - Run `bench new-site <site> --db-host 127.0.0.1 --db-port 3306 --mariadb-user-host-login-scope='%'`.
      The `--no-mariadb-socket` flag is deprecated.
    - Run `clear-cache`. Then run `install-app` for each app in order. Write one log for each app.
    - If an app fails, record it. Skip every app that needs it. Do not stop.
    - Search the `install.py` of every app for records of tree doctypes: Item Group, Customer Group, and
      Territory. Install those apps after the Setup Wizard has run. The ERPNext wizard reuses an existing
      tree root. It does not mark that root as a group.
    - Run `migrate` at the end.

12. Prove that it works.
    - Start the bench. Request `/api/method/ping`. Log in as Administrator. Request the route of each
      app. Request the socketio port.
    - Read the boot data of `/desk`. If `setup_complete` is true, `home_page` must not be `setup-wizard`.
    - Call one endpoint that depends on seed data. For ERPNext, call the POS `get_parent_item_group` with a
      POS Profile.
    - Run `bench flow-server status` in each bench. Frappe 17 starts its flow daemon in `install-app` and
      `migrate`, not in `bench start`, and the daemon outlives the bench. Leave it running. If a test
      stopped it, run `bench flow-server start`.
    - Stop the bench processes that you started for the test.
    - Report: the apps installed, the apps skipped and why, every pinned version, every build deviation,
      and the commands that start each bench and its flow daemon.

OUTPUT
- One directory for each bench. Its `scripts/` folder can run again from any stage.
- A final message that stands alone: the results, the deviations, and the commands that start each bench.
````

## Traps seen in practice

A run in 2026-11 with 46 apps on Frappe 17 (`develop`), in two benches.

- Six standalone apps defined the same module names as one umbrella app. All seven were in one
  `apps.txt`. The umbrella app failed with "No module named" for one of its own doctypes. A second site
  did not help, because the module map covers the bench.
- After the standalone apps left `apps.txt`, the install failed again with the same error. Redis still
  held the old map. `clear-cache` fixed it.
- A scan of the declared dependencies found three conflicting packages at once. `uv` reported them one at
  a time. It also found a fourth, a transitive pin, that the scan could not see.
- One app ran `vue-tsc -b` before its build. A type error in its source stopped the whole `bench build`,
  after 15 other apps had built.
- The `--no-mariadb-socket` flag is deprecated. `--mariadb-user-host-login-scope='%'` replaces it.
- A MariaDB client in `~/.local/bin` was linked to OpenSSL 3 and failed on a system with OpenSSL 4. The
  MariaDB container made a host client unnecessary for the install.
- The user joined the `docker` group, but the open shells did not have it. `sg docker -c` ran compose
  without a new login.
- A kill during `new-site` left a half-made site. Drop it before the next run.
- The yarn caches of 46 apps took 33 GB. They are only needed during the install. Delete them after it.
- One app created the first Item Group and the first Customer Group in its install hook, before the
  Setup Wizard ran. Both records became tree roots, and neither was a group. The wizard reused them. The
  POS then failed with `IndexError` in `get_parent_item_group`. Install such an app after the wizard, or
  check Is Group on both roots.
- The setup of one site came from the ERPNext test bootstrap, not from the wizard. `setup_complete` was
  true, but the `desktop:home_page` default was still `setup-wizard`. The desk looped between `/desk`
  and `/apps`. The wizard sets that default to `workspace` when it finishes.
- A test that ended with a POS Closing Entry submit did not roll back. The submit calls
  `create_merge_logs`, and that function calls `frappe.db.commit()`. The test data stayed and the open POS
  session closed. A backup, a delete by exact names, and a scan of a second dump for those names fixed it.
- Creating the first selling Price List also set it as the default in Selling Settings. That value lives in
  a single-value table, so a scan for rows by creation time does not show it.
- A smoke test stopped the flow daemon and left a stale `flow.sock`. The user then saw
  `flow server unreachable: ConnectError: [Errno 111] Connection refused` in the desk. `bench start` does
  not start the daemon. `bench flow-server start` does.
