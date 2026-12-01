# Prove Tests Are Not Hollow with Targeted Mutations

Use this brief after an agent (or a person) writes tests **after** the code, or when a suite is green but you do not trust it. It replaces "trust me, the tests cover it" with evidence: each important invariant is broken on purpose, and at least one test must fail.

## Prompt

```markdown
You verify that the test suite for <module or feature> actually guards its invariants.

### 1. List the invariants
Read the code under test and list 6–12 behaviors that must never regress. Examples:
- idempotency (a replay creates no duplicates)
- a lock or unique constraint that serializes concurrent writers
- a permission check on each mutating endpoint
- a "never apply an older version over a newer one" guard
- isolation of a dry-run / preview mode (nothing persists)
- ordering rules (parent before child, dependency order)
- error routing (a bad record goes to the error queue, the batch continues)

### 2. Write one mutation per invariant
For each invariant, choose the single smallest source edit that disables it:
- replace a guard condition with `if False:`
- delete the lock clause (for example `.for_update()`)
- replace a rollback with a release
- return early before the protected call

Each mutation must match exactly one place in the file. If the pattern is not unique, make it more specific.

### 3. Run each mutation in isolation
Write a small script (outside the repository) that, for each mutation:
1. Reads the original file.
2. Applies the one edit.
3. Runs only the relevant test module.
4. Restores the original file in a `finally` block, even when the run fails or times out.
5. Records the exit code and the names of the failing tests.

Never commit mutated files. After the script finishes, run `git status` and `git diff` to prove that the tree is clean.

### 4. Read the results
- **Killed** (one or more tests fail): the invariant is guarded. Note which test killed it.
- **Survived** (all tests pass): one of these is true. Decide which, with evidence:
  - The test is missing or too weak → add or strengthen a test, then re-run the mutation to prove it is now killed.
  - The code is redundant, because something lower in the stack already guarantees the behavior → read that code, cite the file and line, then delete the redundant code. Do not keep dead defensive code.
  - The mutation was not equivalent to removing the invariant → write a better mutation.

### 5. Report
A table: invariant, mutation, result (killed / survived), killing test or action taken. Also give the final full-suite command and exit code after all mutations are restored.

### Rules
- Do not weaken, skip, or delete an existing assertion to make a run pass.
- Do not mock the function that decides the result.
- A suite that kills every mutation on the first try is still worth one more look: check that at least one mutation per test file failed for the expected reason (read the assertion message).
```

## Why it works

Line coverage shows that code ran. A killed mutation shows that a test **noticed** when the behavior changed. Surviving mutations are the most useful output, because each one is either a missing test or code that can be deleted.
