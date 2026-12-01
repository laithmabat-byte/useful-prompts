# Salvage an Unmerged WIP Branch Without Merging It

Use this when a branch holds a large "save everything" WIP commit, and `main` has moved on since then. Often parts of the WIP have already landed through other branches. A plain `git merge` of such a branch can look clean and still silently bring back old code.

## Prompt

```text
Branch <BRANCH> is not merged into <MAIN>. Find out what on it is still unique and safe, then bring only that onto <MAIN>, one reviewed slice at a time. Do not run `git merge <BRANCH>`.

1. Protect the work first: `git tag archive/<name>-<date> <BRANCH>`.
2. Find the merge base B and the WIP commit W. For every file in `git diff --name-status B W`, put it in one class:
   - SAME_AS_MAIN: the blob at W equals the blob at <MAIN>. It already landed. Drop it.
   - WIP_ONLY: <MAIN> did not change the file since B. It is unique to the branch.
   - DIVERGED: both sides changed it. Look for the W blob anywhere in <MAIN>'s history of that path
     (`git log --format=%h <MAIN> -- <path>`, then compare `git rev-parse <commit>:<path>`). If you find it, mark
     it STALE: <MAIN> has a newer version. If you do not, it is a real divergence: read both sides.
   - Edits to files that <MAIN> deleted or moved: usually stale docs. Check whether the content was ported, then drop it.
3. Prove what a merge would do. Do it in a throwaway worktree:
   `git worktree add --detach <tmp> <MAIN>`, then `git merge --no-commit -X ours <BRANCH>`.
   For every file that is not WIP_ONLY, diff the result against <MAIN>. A non-empty diff is a silent regression.
   Check those files for duplicate top-level functions or classes: Python and JS let the later copy win.
   Remove the worktree when you are done.
4. Group the unique files by feature: a new app, a behaviour change, tooling, agent or editor config, and junk
   (browser logs, stray .diff files, node_modules). For each group, report:
   - the files and the line count,
   - what still depends on it (installed sites, other code, tests),
   - the risks: behaviour changes for all users, missing UI flows, known failing tests, and changes to the agent
     instructions, which are an owner decision,
   - a recommendation: port, park, or drop.
5. Port each group you keep as its own slice. Check it out with `git checkout <W> -- <paths>`, wire it in,
   then run that slice's test suite and a control run of any failing test on <MAIN>'s code. Mutation-check
   each new guard, run a review gate, and commit. Do not port a group with known High defects into the default
   install or release path: catalog it, and add a test that keeps it out.
6. When nothing unique is left, delete the branch. The archive tag keeps it recoverable.

Report: a table of classes and counts, the regression evidence from step 3, the groups with a recommendation each,
and one question for the owner.
```

## Why each step matters

- **Classifying by blob:** comparing file contents shows what already landed better than commit history does. WIP commits are usually re-committed under other hashes.
- **Merging with `-X ours`:** it settles every conflict in favour of <MAIN>, yet hunks that do not conflict still apply. That is how old code returns without any conflict marker.
- **Duplicate definitions:** an add/add merge can keep both copies of a function. The old copy, placed later in the file, then overrides the reviewed one at runtime.
