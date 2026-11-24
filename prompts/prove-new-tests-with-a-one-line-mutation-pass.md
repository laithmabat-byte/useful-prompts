# Prove New Tests With a One-Line Mutation Pass

Use this after you write tests for new or changed code (by yourself or by a worker agent). A green suite
does not show that the tests can fail. This pass breaks the new code one line at a time and checks that a
test fails each time.

## Prompt

```
You finished a change and its tests are green. Prove that the tests catch faults in the new code.

1. List the decisions in the new code: each check, guard, branch, filter, default, ordering, escape and
   error mapping. Aim for 10 to 30 of them. Leave out pure formatting.
2. For each decision, write one mutation as an exact (file, old text, new text) triple:
   - remove a guard (`if not allowed: raise` -> nothing)
   - make a condition always pass (`if x != y:` -> `if False:`)
   - change a boundary (`<=` -> `<`, `5` -> `6`)
   - drop a filter, a sort order or a call that has a side effect
   - catch the wrong exception (`except FooError` -> `except ZeroDivisionError`)
   - remove an escape in a template (`{{ x }}` -> `{{ x|safe }}`)
3. Write a small script in a scratch directory (not in the repo). For each triple:
   - Check that `old` occurs exactly once in the file. Stop if not: the triple is stale.
   - Write the mutated file.
   - Run only the relevant test files with `-x -q`.
   - Put the original file back in a `finally` block, whatever happens.
   - Print KILLED (a test failed) or SURVIVED (all passed), with the last line of the test output.
4. For each survivor, decide:
   - A real gap: write a test that fails on the mutant and passes on the original. Run the mutant
     again to show that it is killed now.
   - An equivalent mutant: the behavior cannot change (for example, a second guard behind one that is
     already tested). Write one sentence on why, and leave it.
5. Run `git status` / `git diff --stat` at the end and confirm that the mutation script left no file
   changed.
6. Report: the number of mutants, the number killed, each survivor with its decision, and the tests that
   you added.

Rules:
- Never commit a mutant. Never run the mutation script on a dirty tree that you cannot restore.
- Mutate the product code only, never the tests.
- A test that passed at once when you wrote it (characterization) proves nothing on its own: mutate the
  line that it covers.
```

## Notes

- A formatter can rewrap lines after you wrote the triple. When an `old` text is not found, read the file
  again and copy the current text exactly.
- Keep each run to the smallest test files that cover the line. That keeps one mutant to a few seconds.
- A test that reads a result after a timeout or a release can pass for the wrong reason. A first green
  run of a timing test is not a proof: mutate the code that it guards and watch it fail.
