# Inventory a Frontend Before a Redesign

Use this before a rebrand or a redesign of an existing web app, when the rule is "change the look, lose nothing". It produces three documents:
- a screen inventory
- a design document with every decision settled
- a task board that several AI sessions can run without the product owner

## Steps

1. **Show before you plan.** Read the app shell, the routes and the theme setup. Count how colors are used: semantic tokens, raw palette classes and literal hex values. Then build one clickable HTML prototype of the most-used screens in the proposed look, with sample data. Get the owner's approval on the prototype before you write any plan.
2. **Sweep the code in parallel.** Start one read-only agent for each area: shell and global UI, lists and forms and controls, the main transactional screen (for example POS), dashboard and reports and setup, the phone layout, and the per-record-type actions and statuses. Give each agent this brief:

   > Read-only. For each screen, sub-screen, dialog, panel, menu or control in your scope, report: how the user gets there; the data it shows and where the data comes from; every action, shortcut and gesture; permission checks; loading, empty and error states; phone and RTL differences; styling notes (literal colors, inline styles, fixed sizes); and a RISK callout for each feature that a redesign can lose easily. Add `file:line` references. Report only what the code shows. End with suggested redesign tasks, each with files and acceptance checks.

3. **Save the raw reports** in the repo next to the design document. Tell the readers that line numbers in the reports may be wrong.
4. **Separate three kinds of work:**
   - restyle and re-layout, with no behavior change
   - new features that the prototype needs and that do not exist yet (data sources, server methods)
   - bugs that the sweep found

   Fixing a bug changes behavior, so each bug gets its own decision.
5. **Settle every decision with the owner now** if the run will be unattended. Ask only questions whose answers change what gets built. For each one, give named options and a recommendation. Typical questions:
   - Where does new content live?
   - What do "low stock" and "overdue" mean?
   - Do the bugs get fixed?
   - Merge only, or deploy too?
   - Which permission mode do the sessions run in?
   - Which site holds the sample data?
6. **Write the task board** for one orchestrator and N workers:
   - waves: setup, foundations, screens, bug fixes, then audits and release
   - an exclusive file-lock table that covers every file, with a catch-all lock, and a script that checks it
   - for each task: depends-on, locks, the inventory sections to keep, a "Keep" list of easy-to-lose behavior, and checks that name real tests
   - three review rounds for each task, with a reviewer that did not write the code
   - a test and screenshot recipe that works per worktree: a dev server per worker, separate test users with limited roles, and a standalone seed script with no HTTP endpoints
   - a start-here section with the prompts for the orchestrator and the workers
7. **Review the plan in three rounds** with a fresh peer session that checks every claim against the code. Things that reviewers found in practice:
   - the bench or interpreter loads code from fixed install paths, so symlink swaps do nothing
   - a token mapping also recolors tooltips, toasts and badges that share the variables
   - print output picks up the new theme through copied CSS
   - matching actions by translated label breaks in other languages
   - a widget inside a shadow root ignores outside CSS
   - a stored status that another save recomputes
   - deploy scripts that need a clean tree and a confirmation flag
   - permission prompts that stall an unattended run
