# Additive Simple UI over a Large Platform Prompt

A brief for an AI coding agent that adds a small, friendly interface on top of a
large business platform, as one app that can be deleted. The agent adds no
tables and no hooks into other apps. Every record goes through the platform's
own document lifecycle, so it shows at once in the full interface.

The brief also makes the agent prove the claims that are easy to make and hard
to keep: that tests left nothing on a working site, that the screens run in a
real browser, and that the app can really be removed.

Written for a Python web framework with installable apps and a document model,
for example Frappe and ERPNext. Adjust the commands to the stack.

---

## Copy-Paste Prompt

````markdown
ROLE
You add a simple interface for <AREAS, for example sales, purchases, stock> at
<ROUTE> to <PLATFORM>. You work only inside one new app at <APP PATH>.

LAWS
1. Change no file in any other app.
2. Add no table, custom field, property change or document hook.
3. Write only through the platform's document lifecycle. Never write to a
   ledger table directly.
4. Every endpoint checks permission. Never bypass permissions.
5. Reads accept GET only. Writes accept POST only.
6. Never commit inside a request handler.
7. Copy only allowed keys from a request into a document.

FIRST
1. Read the controllers you will call. Do not assume a signature or a field.
2. Find which values the full interface fills in the browser. Default taxes
   and price lists are common. The server does not fill those for you.
3. Check each command and path in this brief. Report the ones that do not exist.
4. Back up the site. Record a checksum of every table. Record a hash of every
   file, and the name of every folder, outside the database.

BUILD
- A thin service layer that hides the platform's field complexity.
- One standalone page that uses <DESIGN TOKENS FILE>. Use logical CSS properties
  only if the product is bilingual.
- A link from every row to that record in the full interface, and a link from
  the shell to the full interface.
- Build the page from text nodes. Never insert server data as HTML.
- Remove the platform's name from error text before it is shown, if the brand
  requires this.

TEST
Run integration tests in one transaction per test class, and roll it back.
Make the tests fail when they would leave data behind:
- Patch the database commit to raise.
- Refuse schema statements, which commit implicitly.
- Stop writes to stores outside the transaction, such as search index files.
- List the tables that do not support transactions. A rollback does not undo
  writes to them. A fixture such as a new user can fire other apps' hooks that
  write to these tables and to disk.
- Clear caches that keep rolled-back values, at the start and end of each class.
Give each test its own savepoint, unless the test is one ordered story.
Check exact response keys, exact status codes, ledger postings, and permission
denials for a user with no roles and for a user with the wrong role.

PROVE
1. Compare the checksums after the run. Explain every difference.
2. Open every screen in a real browser. Python tests cannot see a script error.
   If no browser tool is connected, drive a headless browser.
3. Stub the API in that browser to review full tables, both languages and phone
   width, and to read the exact payload each form sends. Nothing is written.
4. Simulate removal in one process: block the import and hide the app from the
   app list. Then call the login page, the boot payload and the app list. Run a
   control with the app present, so a failure in your harness is not reported
   as a failure of the app.

REPORT
Start with what you could not verify. Then list every deviation from this
brief, and each step the owner must still do.
````
