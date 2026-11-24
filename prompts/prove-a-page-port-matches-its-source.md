# Prove a Page Port Matches Its Source Prompt

A brief for an AI coding agent that moves a finished web page onto another
stack (a static site into a server-rendered template, for example) and has to
prove the result is the same page, not a look-alike. Eyeballing two tabs misses
a changed line height, a purged rule that only matters at one width, and a tab
state nobody clicked. The proof here is mechanical: every element compared with
a fresh build of the source, in a real browser, at several widths and in every
language, with a control run showing the comparer can see a difference.

Written for a page with a compiled stylesheet and a template engine on the
server. Adjust the commands to the stack.

---

## Copy-Paste Prompt

````markdown
ROLE
You port one page and prove the port is faithful. You do not change the source
repository, and you do not commit, push or deploy. Anything you did not run is
written "NOT RUN".

INPUTS
- The source repository of the page, and the target application.
- The list of changes that are wanted on purpose. Everything else must match.
- A running local copy of the target.

STEPS
1. BUILD THE SOURCE FRESH. Copy it to a scratch directory and build it there.
   Never trust a checked-in build: compare it with the fresh one and say which
   parts are stale. The fresh build is the reference for every later step.
2. READ THE TARGET'S TRAPS BEFORE WRITING. Check at least: a page cache keyed by
   route (one template serving several languages will mix them), which redirect
   code a page raises (browsers keep a 301), whether the template engine resolves
   `x.items` to the dictionary's own method, whether undefined values fail or
   print their own source, and whether the repository ignores new templates.
3. WRITE THE TESTS FIRST, against the requirements and not the implementation,
   and watch them fail for the expected reason.
4. GENERATE, DO NOT RETYPE. Produce the copy, data and icons by script from the
   source files, then compare the result with the source data value by value.
5. KEEP THE CASCADE. If the source compiles CSS into layers, keep the layers:
   flattening them changes which rule wins. Reduce the stylesheet against the
   HTML the target really renders, then confirm every class on the page still
   has a rule. Test the reducing script on escaped selectors first.
6. COMPARE IN A REAL BROWSER. Load the reference and the port side by side at
   about six widths from phone to wide desktop, in every language and in every
   interactive state. Remove only the deliberately changed nodes from both. Then
   compare, element by element in document order: tag, classes, own text, key
   attributes, bounding box and a long list of computed styles. Also report
   horizontal overflow, failed requests, console errors and which fonts loaded.
7. DIFF THE PIXELS of full-page screenshots of the same states.
8. RUN A NEGATIVE CONTROL. Inject one small style change into the port only. The
   comparer must report differences. A result of zero means nothing until this
   control has failed as expected.
9. CHECK THE DELIBERATE CHANGES SEPARATELY, because step 6 removed them: their
   visibility at each width, overlap with their neighbours, and that they work
   when clicked.
10. REUSE THE SOURCE'S OWN BEHAVIOUR AND ACCESSIBILITY TESTS against the port.
    Run them on the reference first as the baseline.
11. AUDIT EVERY LINK on the rendered page against the target. A page moved alone
    usually points at pages that did not move. Report them; do not hide them.
12. MUTATE. In a copy, break one behaviour at a time and restore it: routing,
    the language rule, caching, the cascade, each compliance rule. Every mutant
    must fail a test. A survivor means a missing test, so add it and re-run.
13. PROVE NOTHING ELSE MOVED. Before the first test, back up the environment and
    record a fingerprint (row counts, settings, the status of a list of routes).
    Compare after the last test. Only the intended routes may differ.

REPORT
Lead with what was NOT RUN. Then: the deliberate differences, the counts from
each check, the dead links, and any decision that belongs to the owner.
````
