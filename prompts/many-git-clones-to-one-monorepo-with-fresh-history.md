# Many Git Clones into One Monorepo Prompt

A brief for an AI coding agent. The agent turns a directory of many git clones into one git repository
with a new history. It removes the history of each clone. It proves that no file changed, and it records
where each directory came from.

Use it when you want a private monorepo that does not carry the upstream history. To keep the upstream
history, use git subtree merges instead.

---

## Copy-Paste Prompt

````markdown
ROLE
You merge many git clones into one monorepo with a new history. You lose no file. You keep no old history.

INPUTS
- CLONES: a directory that holds one git clone for each repository, as direct children.
- REMOTE: the URL of an empty private repository. Optional. Do not push without it.

RULES
- Print the counts before you change anything.
- Do not delete history before you prove that nothing in it is needed. Move it first. Delete it last.
- Do not use `git add -A` for the import. Build the index from the tree of each clone.
- Do not add the upstream repositories as remotes or tags. A later `git fetch --all` brings the history back.
- Use the configured git identity. Do not set one. Stop if there is none.
- Do not create a remote repository and do not push until the user names the remote.

STEPS
1. Check each clone. Change nothing.
   - Print the branch, the HEAD commit, the origin URL, and the tracked file count of each clone.
   - Group the origin URLs by owner. Report each clone that has a different owner.
   - Stop and ask the user if a clone has any of these: uncommitted changes, untracked files, commits that
     no remote has (`git rev-list --count --branches --not --remotes`), stashes, a second local branch,
     a detached HEAD, or Git LFS (`filter=lfs` in a tracked `.gitattributes`).
   - Count the tracked entries of mode 160000 (submodules), the tracked files over 50 MiB, the `.git`
     paths below the top level, and the names that differ only by case.

2. Rehearse. Run the whole plan read-only. Print the clone count, the file count, the first commit
   subject, and the first lines of the manifest.

3. Move the history out.
   - Make a holding directory on the same filesystem.
   - Rename each `.git` into it. A rename takes no time and no space.
   - If a later step fails, rename every `.git` back and remove the new repository.

4. Import each clone, in sorted order.
   - Read the file list from `git ls-tree -r -z HEAD` of the old repository. Skip the mode 160000 entries.
   - Run `git update-index --add -z --stdin` with the clone name as the path prefix. This step does not
     read `.gitignore`. A file that upstream tracks and also ignores stays in.
   - Run `git write-tree`, then `git commit-tree` with no second parent. Use the subject
     `Add <name> from <upstream URL> (<branch> @ <12-character commit>)`. List the skipped submodules in
     the body.

5. Write the manifest and commit it last.
   - One table with the columns path, upstream URL, branch, and imported commit.
   - One table for the skipped submodules, with path, submodule, URL, and pinned commit.

6. Verify, before you delete anything.
   - For each clone, compare the mode and the blob hash of every path in the old HEAD tree with the new
     tree under the clone name. They must be equal.
   - The new repository has one commit for each clone plus one. The tracked file count equals the sum of
     the clones plus one.
   - `git status --porcelain` prints nothing.

7. Run `git gc` and `git fsck`. Print the pack size.

8. Delete the holding directory. Do this only after step 6 passed. Expect to free less disk than its size
   when other copies of the repositories share the data by hardlink.

9. Search the scripts and documents of the user for the path of the clones. A script that runs
   `git clone --local` from a clone now fails. Report each hit. Do not change the scripts.

10. If the user gave REMOTE, push.
    - GitHub rejects a file over 100 MiB. It also limits the size of one push.
    - If the pack is large, push the commits in pieces: `git push origin <commit>:refs/heads/main`.

OUTPUT
- A final message that stands alone: the path of the repository, the commit count, the file count, the
  pack size, the skipped submodules, the scripts that used the old clones, and the command to push.
````

## Traps seen in practice

A run in 2026-11 with 130 clones. The clones held 63,000 files (2.3 GiB) and 8 GiB of history.

- `git add -A` skips a file that the upstream repository tracks and a `.gitignore` also matches. The index
  built from the old tree keeps it.
- Eighteen submodule entries sat in 15 clones. The clones had not checked them out, so the directories
  were empty. The new repository has no root `.gitmodules` entry for them, so
  `git clone --recurse-submodules` would fail. The import skips them and lists them in the manifest.
- The owner of one clone was a person, not the organization. The grouping by owner found it.
- A build script cloned each app with `git clone --local` from the directory of the clones. That step
  fails after the conversion.
