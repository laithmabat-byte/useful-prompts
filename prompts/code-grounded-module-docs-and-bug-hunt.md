# Code-grounded module docs and bug hunt (parallel agents)

Use this when a product needs end-user docs that are true to the code, and you also want a
functional bug sweep of the same code. One shared brief goes to N agents, and each agent owns a few
chapters.

## How to run it

1. Write the shared brief below to a file, with the placeholders filled in.
2. Start one agent per group of modules, all at once. Each prompt says only: "Read and follow
   <brief path>. Your chapters: <slugs>. Focus areas: <doctypes, files, flows>."
3. When they finish, the lead does the following:
   - builds once;
   - checks that each language pair has the same questions, placeholders and markers;
   - greps for any wrong claim that spread across pages (one agent may prove a brief assumption
     wrong, so fix it everywhere);
   - merges and dedupes the bug lists into one report.

## Shared brief (template)

```
Goals:
1. Find functional bugs in the product code behind your modules.
2. Rewrite your chapters as simple how-to docs, proven by the code.

Access: <product repo> is read-only. Static reading only: no servers, no DB, no git changes.
Write only <docs dir>/<lang>/<slug>.md. Do not build.

Page format: a short intro, then H2 sections that are each a question ("How do I …?"), ordered from
the most common task to the rarest. Each has a one-line answer and numbered steps, with the exact
screen labels in bold. End with "What can't it do yet?" and "Related guides".
Placeholders go on their own line: [SCREENSHOT: what it shows] or [RECORDING: flow].
Translations: look up the exact on-screen label in the locale files. If a label is odd, use the
natural word and name the screen label after it.
Claims: only what the code proves. Everything else gets a visible [TO CONFIRM].
Do not state menu paths unless the code proves them. Otherwise point the reader to search.

Bugs: wrong postings, validations that block valid work, broken flows, role bundles that cannot do
their job, feature gates that hide what an answer turns on, and translation breakage. Trace each
one end to end. No guesses.

Reply with:
- the chapters and their questions;
- the bugs (severity, file:line, scenario, evidence, confidence);
- new [TO CONFIRM] items;
- product facts with their source lines.
```

## Lessons

- Agents copy the brief's assumptions. A wrong UI hint in the brief ("search bar at the top") spread
  to 20 pages until one agent disproved it. Keep the brief to facts you have verified.
- Role and permission gaps are the richest source of bugs. Compare each role bundle against the
  doctype permission rows.
- YAML front matter breaks on an unquoted ": " in a description. Quote descriptions.
- Before anything else, confirm which codebase is the live product the readers use. A brand can have
  two products. Docs written from the wrong repo had to be redone in full.
- Before a deploy, check what the target address serves now. The domain had moved to another app,
  and an unpinned `@latest` deploy tool failed halfway.
