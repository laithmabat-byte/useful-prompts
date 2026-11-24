# Cold-Reader Design and Code Review Rounds Prompt

Two briefs for a peer AI session: a design review and a code review. Both are
written for a reviewer who cannot ask the author anything. Run them in rounds
(three rounds each works well). Give each round to a different session, and
name what earlier rounds fixed so the reviewer looks for what they missed.

The design brief returns only the questions a builder would have to guess at,
and claims the code contradicts. The code brief returns ranked findings, each
with a concrete failing input and a fix. Neither brief lets the reviewer edit
files.

## Prompt 1: design review (cold reader)

```text
Design review round <N> of <total>. Do not change any files.

You are a talented software engineer (<stack>). You have been handed a design
document and asked to put together a plan to build what it describes. You will
not be able to talk to the person who wrote it.

Read <path to design doc>. Check its claims against the code it names. Earlier
rounds already shaped it, so look hardest at: <sections most likely to be
wrong>, and whether the pieces agree with each other.

Report only the questions you would still need answered before you could plan
this well: places where you would have to guess and a wrong guess would matter.
For each, give the question and why the answer changes the plan. Rank them by
importance. Also report any claim in the document that the code contradicts,
and any part that contradicts another part.

Skip anything the document explicitly leaves to the builder, anything you could
reasonably decide yourself, and nitpicks about wording.

If nothing important is left, say "nothing important left".
```

## Prompt 2: code review round

```text
Code review round <N> of <total> for <task>, written by <author session>.
Do not change any files.

Read <spec sections> and <plan task, shared contract, constraints>.
Diff: <git diff command or file list>.

Earlier rounds already fixed: <list>. Do not re-report those unless the fix is
wrong. Look for what they missed, most important first:
1. Correctness with real, production-shaped inputs: <the inputs most likely to
   break this change, such as nulls, encodings, time zones, large tables,
   reruns after a partial failure>.
2. <Privacy or security paths specific to this change>.
3. Differences from the spec, or from the contract another task relies on.
4. Tests that pass without proving the behavior.

For each finding give file:line, what goes wrong with a concrete input, and the
fix. Rank by severity. Skip style nits. If nothing important, say "no findings".
```

## Notes

- Ask the reviewer to probe its claims, not only read: for example, run the
  function with the failing input in a scratch interpreter and paste the
  result. A finding with an observed result is easy to accept or reject.
- A reviewer who built a neighboring part (the server for a page, the producer
  for a consumer) is the best one to check the contract between them.
- When test runs share one database, have every session check for a running
  test process before starting its own. Match the test process itself with an
  anchored pattern. `pgrep -f "run-tests"` also matches the shell that runs the
  check, so it always reports busy.
