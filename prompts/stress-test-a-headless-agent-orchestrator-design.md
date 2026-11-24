# Stress-Test a Headless Agent Orchestrator Design

Use this prompt before you write code for a system that runs coding agents (`claude -p`, `agy -p`, or similar) as parallel, stateless workers. Give the agent the path to the design document.

## Prompt

```
Read <path to design document>.

Act as a skeptical staff engineer. Do not praise the design. Find the flaws, the
failure modes, the CLI flag mistakes and the simpler alternatives before any code
is written.

Rules:
- Check every CLI flag in the design against `<cli> --help` on this machine.
  For each flag that changes behaviour (permission mode, allow/deny lists,
  output format, structured output, session persistence), run one cheap probe
  in a throwaway git repo with the smallest model and report what happened.
  Say which claims you probed and which you did not.
- Measure the real starting context of one worker (usage fields of a trivial
  run) with the default settings and with the minimal mode the CLI offers.
  Compare it with any token target in the design.
- Do not treat deny rules on shell commands as a security boundary until you
  have tried a trivial variant (for example `git -C . commit` against a deny
  rule for `git commit *`).

Review these areas:
1. Parallel workers in one working tree: imports of half-written files, test
   databases and caches, `git status` attribution between workers, git commands
   that act on the whole tree (stash, checkout, restore, clean). Decide if one
   worktree per worker must be mandatory.
2. Worker CLI mechanics: flag conflicts, flags that need other flags, how
   denied tool calls show up in the result, where structured output appears in
   the stream, how the run reports success when the worker could not run tests,
   user hooks and plugins that the worker inherits.
3. Mid-task questions from a stateless worker: the cost of a fresh restart
   versus session resume, and what context to carry across.
4. Scope prediction: where the planner's list of allowed files will be wrong,
   and how the scope gate can accept legitimate extra edits without losing good
   work.
5. Minimum viable version: which parts give most of the value in a small
   amount of code, and which parts to cut from v1.
6. A ranked list of changes that must be made to the design before
   implementation starts.

Give evidence for each finding: the probe output, the help text, or the line
of the design. Mark each finding as verified or as reasoning only.
```

## Known traps (Claude Code 2.1.x, agy 1.5.x)

- `claude -p --output-format stream-json` fails without `--verbose`.
- With `--permission-mode acceptEdits`, a Bash call that no allow rule covers is denied without a prompt. The run still ends with `subtype: success` and `is_error: false`. The denial is only in `permission_denials` of the result event.
- `--allowedTools` sets permission rules. It does not limit which tools exist. Use `--tools` for that. A bare `Bash` allow rule approves every shell command.
- A deny rule such as `Bash(git commit *)` does not stop `git -C . commit ...`.
- With `--json-schema`, the parsed object is in `structured_output` of the result event.
- A worker inherits user hooks, plugins, MCP servers and CLAUDE.md files. A trivial run can start near 30k tokens. `--safe-mode` drops most of that. `--bare` drops more but needs an API key (no OAuth).
- `--permission-mode acceptEdits` alone denies Edit/Write outside the working directory. A bare `Edit` or `Write` allow rule removes that limit, and the worker can write into the main checkout from its worktree.
- `--session-id <uuid>` + `--resume <uuid>` works with `--safe-mode` and `--json-schema`, and the resumed run returns `structured_output` again. Resume also works from a different working directory, so the orchestrator must pin the cwd. Reusing a session id fails with `Session ID ... is already in use`.
- `git stash` and all refs are shared across worktrees. A stash in one worktree shows in every other worktree's `git stash list`.
- `git checkout HEAD -- a.py new.py` fails for the whole command when `new.py` is untracked, so `a.py` is not reverted either. `git diff` leaves out untracked files.
- A pytest collection `ImportError` exits with code 2 and hides every test in that module, including old tests that should pass. A hollow test (`import new_module; assert True`) also "fails red" this way. A red check needs per-test outcomes (junit) and an assertion-level failure, not `exit != 0`.
- Two branches that both append to the end of the same file (`.po`, `conftest.py`, `patches.txt`) always conflict in a merge. `merge=union` resolves the text, but can leave duplicate `msgid` entries that `msgfmt --check` rejects.
- `PYTHONPATH` wins over path-style `.pth` editable installs and over setuptools finder hooks (appended to `sys.meta_path`).
- `acceptEdits` confines only the file tools. An allowed interpreter rule (`Bash(python *)`, `Bash(pytest *)`, which runs `conftest.py`, `Bash(node --test *)`) or `git diff --output=<path>` writes anywhere. Read-only commands such as `ls` in the working directory run without an allow rule.
- `--add-dir <dir>` with `acceptEdits` approves writes in that directory, not only reads.
- Claude Code's built-in sandbox on Linux needs `bubblewrap` and `socat`. If one is missing, it prints a warning on stderr and runs unsandboxed. A `bwrap --ro-bind / / --bind <worktree> ... --bind ~/.claude --bind ~/.claude.json` wrapper around `claude -p` works with OAuth and blocks writes outside the worktree. `bwrap --tmpfs <path>` fails when the path does not exist under a read-only root.
- `--safe-mode` loads no `CLAUDE.md` or `AGENTS.md` at any level. Put the project rules into the prompt yourself.
- With stdin not redirected, `claude -p` waits 3 s for stdin on every run. One argv argument is limited to 128 KiB on Linux. Send the prompt on stdin.
- For a read-only planner, `--tools Read,Grep,Glob` is what prevents writes. `--permission-mode dontAsk` keeps reads in cwd. `--permission-mode plan` reads outside cwd and can run on a different model than `--model`, while the `init` event still shows the requested model.
- `subprocess.Popen(..., start_new_session=True)` children survive `kill -9` of the orchestrator, and Ctrl-C does not reach them. `bwrap --unshare-pid --die-with-parent` leaves no survivors. A marker in the child environment lets a restart find orphans in `/proc/*/environ`.
- A red/green test gate: one pytest collection error stops the whole session, so other files have no results. Use `--continue-on-collection-errors`. An `ImportError` or `TypeError` raised inside a test body is a JUnit `<failure>`, the same as an assertion. Classify by exception type, because `import new_thing; assert True` fails on base and passes after the change.
- `node --test --test-reporter=junit` sets `classname="test"` on every case, uses an absolute `file` attribute, and puts the error class only in the body (`ERR_ASSERTION`). A file that fails to load shows as one case named after the file. A directory argument runs as one file.
- `agy -p --mode accept-edits` runs shell commands without asking. agy has no allow/deny lists, no budget cap and no session-persistence switch. Its stream uses `{"event": ...}` objects, not `{"type": ...}`, so it needs its own parser. `--print-timeout` defaults to no limit.
