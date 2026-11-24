# TDD a Frappe DocType on a Shared Bench

A worker brief for porting or building a Frappe DocType with genuine
red-green TDD when several agent sessions share one checkout, one
branch and one bench site. Written after a multi-worker HR-module
port; every rule below earned its place.

## The problem

Integration tests for a new DocType cannot fail "cleanly" until the
table exists: without the schema every test errors on migrate or
import instead of failing on behavior, which proves nothing. But
writing the full implementation first forfeits RED. And on a shared
bench, migrate and run-tests collide between workers.

## The brief

You are building DocType `<Name>` with controller logic, permission
hooks and helper modules, test-first, in a checkout and bench shared
with other workers.

### Stage 1 - tests plus stubs (no lock needed)

1. Write the full test suite first: one test per behavior named in
   your task, plus regression pins for behavior that must NOT happen
   (negative guards). Use direct function calls with `frappe._dict`
   docs to test permission hooks whose consumer DocTypes land later
   in another task; assert the SQL strings of
   `permission_query_conditions` as pinned contracts.
2. Write the DocType JSON completely (schema is wiring, not behavior).
3. Write STUBS for everything else: a controller class with only the
   naming mixin, helper functions that return `None`/empty, permission
   functions that return `""` (no restriction) or `True`. The point:
   `migrate` succeeds, imports succeed, and every test fails on an
   ASSERTION, not an error. A test that errors at RED proves nothing.
4. Register hooks and series/wiring entries now - they are plumbing
   the tests exercise, not the behavior under test.

### Stage 2 - RED under the lock

Acquire the bench mutex (below), `migrate`, run ONLY your own test
modules. Record the failing output. Then audit the RED honestly:

- A negative guard that passes against stubs is fine - name it and
  name the positive counterpart that failed and drives the code.
- A behavior test that passes against stubs is a bug in the test or
  an accident of the framework. Chase it. (Example from the field: a
  "prefers the Active row" test passed pre-fix because that fork's
  `get_value` happened to order by `creation`; the fix was a second
  adversarial fixture shape that genuinely failed.)

Release the lock before implementing.

### Stage 3 - GREEN under the lock

Implement, re-acquire, `migrate` only if a JSON changed, run your
modules plus every existing suite that names a file you changed
(grep the test dirs), lint only your changed files, release, commit.

## Bench mutex (one shared site)

- Acquire with `mkdir /tmp/<project>-bench-lock` - success means
  yours. On failure wait 60s and retry in a BACKGROUND loop, bounded
  (for example 20 tries), never a foreground sleep.
- After acquiring, check for stray runs:
  `pgrep -f "bench_helper frappe --site \S+ run-tests"` must be empty.
- Release with `rmdir` IMMEDIATELY after the bench work, even on
  failure.
- **Never chain the release after a `;`.** A compound
  `mkdir lock && work ; rmdir lock` deletes ANOTHER WORKER'S HELD
  LOCK when the mkdir fails: the `&&` chain stops but the
  `;`-separated rmdir still runs. Release only on a path that proves
  acquisition (separate call, or
  `if mkdir ...; then trap 'rmdir ...' EXIT; ...; fi`). If you do
  delete a held lock, restore it instantly and tell the coordinator.

## Shared-checkout git rules

- Stage ONLY your own files by explicit path. Never `git add -A`,
  `git add .`, `git stash`, `git reset`, `git checkout --`, no branch
  switches.
- Other workers' uncommitted files will be in the tree: leave them
  alone, never "clean up". If another worker appends to a file you
  own, escalate to the coordinator before committing it - do not
  rewrite their lines and do not silently absorb them.
- Commit early with a conventional message; the final PR assembles
  the branch.

## Authorization lessons that belong in the tests

- `check_permission("create")` runs on the CLIENT'S in-memory doc
  before `validate` derives or cleans fields. Never authorize from a
  doc field the request body controls (an approver, an owner, a
  linked account); compare against the STORED authority record, and
  refuse the privileged arm for `create` outright when that actor
  never creates.
- User Permissions apply to link fields too: a self-referential link
  (manager, parent record) needs `ignore_user_permissions` or the
  restricted user cannot read their own row. Test the DEFAULT
  configuration path with a non-Administrator user - a suite where
  every permission test opts out of the default is how this escapes.
- A guard that protects "admin" roles only is calibrated to the
  source project's role model; re-derive the protected set from YOUR
  role model (which lesser role could capture or disable which
  greater role's user?).
- A uniqueness guard scoped to one status invites a stale-row shadow
  (rehire shape): make every lookup that resolves "the user's row"
  prefer the live status explicitly.
