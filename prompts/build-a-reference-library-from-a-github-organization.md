# Reference Library from a GitHub Organization Prompt

A brief for an AI coding agent. The agent clones the open-source repositories of one GitHub
organization into one directory. People and coding agents can then read and search the source.

The user names categories. Examples are apps, AI, MCP servers, agent skills, tools, and docs. The
agent decides from data which repositories fit. It does not guess from names.

The brief does not need the `gh` tool. It uses the public API, so it needs no login. It keeps scripts
and logs outside the target directory.

---

## Copy-Paste Prompt

````markdown
ROLE
You build a local reference library. You copy every open-source repository of a GitHub organization
that fits the categories below into one directory. People and coding agents then read and search the
source.

INPUTS
- ORG: the name of the GitHub organization or user.
- CATEGORIES: what to keep. Example: "business apps, AI, MCP servers, agent skills, tools, docs".
- DIR: the target directory. The default is the current directory. Each repository gets one folder.

If an input is missing, ask once. Then work without more questions.

RULES
- Keep scripts, API dumps, and logs in a scratch directory. Never put them in DIR or in a clone.
- Decide from data. Print the numbers before you choose.
- Do not install tools. Do not change the git configuration. Do not run code from a clone.
- Clone only from ORG. The one exception is a repository that a deprecation notice in ORG points to.
  Tell the user about each exception.
- Do not ask for approval before you clone public repositories.
- State the scope and the clone depth in your final message. Then the user can correct them.

STEPS
1. Check the environment.
   - Make sure `git`, `curl`, and `python3` (or `jq`) exist.
   - If `gh` is missing or not signed in, continue. The public API needs no login. It allows 60
     requests an hour.

2. List every repository.
   - Request `https://api.github.com/orgs/<ORG>/repos?per_page=100&page=<N>&type=public`. Start with
     N=1.
   - Increase N until a page is empty.
   - If the request returns 404, use `https://api.github.com/users/<ORG>/repos` instead.
   - Save the JSON in the scratch directory.
   - Request `https://api.github.com/orgs/<ORG>`. Compare `public_repos` with the length of your list.
   - If the two numbers differ, find the missing repositories before you continue.

3. Triage with data.
   - Print each repository that is active and is not a fork. Show name, stars, size in KB, language,
     last push, and description.
   - Search all repositories for the category keywords. Include archived repositories and forks.
     Search name, description, and topics.
   - List the repositories that match a category and are archived.
   - If a category has no match, say so. Do not fill it with repositories from other owners.

4. Check the archived repositories before you remove any.
   - Read the first 20 lines of the README of each archived repository that matches a category. The
     URL is `https://raw.githubusercontent.com/<ORG>/<name>/HEAD/README.md`.
   - Follow every pointer in a deprecation notice.
   - If a notice says the code moved into another project, make sure your selection includes that
     project.
   - If the API answers 301 for a repository, repeat the call with `curl -L`. Read `full_name` in the
     answer.
   - If the new owner is a personal account, clone from the new URL. Tell the user.
   - If the API answers 404 and `git ls-remote` asks for a password, the repository is private. Skip
     it. Tell the user.

5. Write the selection as a script.
   - Save the script in the scratch directory. Then you can run it again.
   - Start with every repository that is not a fork.
   - Remove marketing websites.
   - Remove repositories of design files, fonts, and binary assets.
   - Remove sites made for one customer.
   - Remove stale internal CI and release tools.
   - Remove empty repositories (size 0).
   - Remove repositories with no push in the last N years. Start with N=3.
   - If a stale repository still has value, put it on an allow-list. Examples are docs repositories,
     localization examples, and tutorial apps.
   - Keep archived repositories that match a category.
   - Print the number of skipped repositories for each reason, the total size, and the eight largest
     repositories.

6. Choose the clone depth.
   - Default to full clones. A full clone is the literal meaning of "checkout". It keeps `git log`
     and `git blame`.
   - If the total size is more than a few tens of gigabytes, or the user wants a snapshot, use
     `--depth 1`. Later, `git fetch --unshallow` restores the history.
   - Expect more disk use than the `size` field shows, because the working trees add to it.
   - Check that the disk has free space of 1.5 times the total size. If it does not, tell the user and
     stop.
   - Tell the user which depth you chose.

7. Clone in parallel.
   - Write the clone script in the scratch directory.
   - Start the largest repositories first.
   - Run six clones at the same time with `xargs -P 6`.
   - Try each repository three times. Wait longer after each failure. Delete a half-finished directory
     before each retry.
   - Set `GIT_TERMINAL_PROMPT=0`.
   - Clone with `git -c credential.helper= clone --quiet <url> <DIR>/<name>`. Without
     `-c credential.helper=`, a missing helper (for example `gh`) makes every failure noisy.
   - Write one line for each repository: `OK`, `SKIP`, or `FAIL`. Write a last line
     `DONE ok=<n> skip=<n> fail=<n>`.
   - Run the script in the background.
   - Start a watcher. It reports each failure, each stall, a heartbeat every four minutes, and the end.
   - Define a stall as no growth of `du -sb DIR` for five minutes. Do not define it as no finished
     repository. The first large clones take several minutes.

8. Verify the clones yourself. The exit code of the script shows only its last command.
   - Check that every selected name has a `.git` directory.
   - Check that DIR holds nothing else.
   - Check that each clone is on the default branch from the API data.
   - Check that `git ls-files` is not empty in each clone.
   - Check that `git status --porcelain` is empty in each clone.
   - Look for `.gitmodules` in each clone. A plain clone leaves submodules empty. Read their URLs.
   - Skip a submodule that only pins a repository you already cloned. Initializing it copies the whole
     history again.
   - Look for `filter=lfs` in `.gitattributes`. Without git-lfs, the files are pointer files.

9. Report in one short message.
   - State the number of repositories, the total size on disk, and the clone depth.
   - State what you left out and why. Give a count for each reason. Name the repositories the user may
     want back.
   - State the moved and private repositories you found.
   - State the submodule and LFS findings.
   - Offer a catalog with one line for each repository.
   - Build the catalog from the GitHub description. If the description is blank, use the first lines
     of the README. Mark each line you inferred from the name.

OUTPUT
- DIR/<name>/ for each selected repository. Change nothing inside a clone.
- No new files in DIR.
- The scratch directory holds the API dump, the selection script, the clone list, and the logs.
````

## Traps seen in practice

A run in 2026-11 against an organization with 237 public repositories.

- The MCP repository, three AI repositories, and the two large docs repositories were archived. A rule
  that skips archived repositories drops all six.
- An archived README said that work continued in a sibling repository. The organization listing did
  not contain it. It had moved to a maintainer's personal account. The API answered 301.
- A second README pointed to a repository that was not public. The API answered 404, and
  `git ls-remote` asked for a password.
- The `gh` tool was not installed. Three unauthenticated API pages held all 237 repositories.
- The clone script exited with code 0 because its last command was a pipe. The exit code did not count
  failures. The `DONE` line and a check of each clone did.
- Fourteen of the 15 repositories with submodules pinned the same UI library. The selection already
  held it. Initializing them would have copied its 1.3 GB history 14 times.
- GitHub reported 8.3 GB for the selection. The disk held 11 GB. Two docs repositories grew the most.
  One went from 0.97 GB to 2.1 GB.
- New and internal repositories had no description. The first lines of the README filled every gap
  except two. Those two repositories had no README.
