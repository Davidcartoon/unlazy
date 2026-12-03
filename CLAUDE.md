# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`unlazy` is a skill for AI agents. The skill text is `SKILL.md`. Small Node scripts enforce it.

The idea: write a list of checks ("gates") before the work starts. The work is done only when every check passes.

The skill text (`SKILL.md`, `references/`, `templates/`) and the scripts are one contract. A change to one must match the other.

## Commands

No install step. You need Node 16 or newer. There are no dependencies.

```text
npm test                                   # run all 7 test files, one after another
node tests/run-tests.mjs <name>            # run one file, only tests whose name contains <name>
node tests/dispatch-tests.mjs <name>       # the name filter also works here
node tests/lint-tests.mjs <name>           # and here
node tests/self-check.mjs                  # checks the scripts, templates and the paths SKILL.md names
node scripts/gate-check.mjs --help         # full checker options
```

The other test files (`hardening-tests`, `stress-tests`, `contract-tests`) have no name filter.

CI (`.github/workflows/test.yml`) runs `npm test` on Ubuntu, Windows and macOS, with Node 16, 20 and 24. One more job runs on Windows with a fixed version: Node 22.14.0 and libuv 1.49.2.

## How a gate passes

A gate has a command (`CHECK:`) and an expected text (`EXPECT:`).

- The gate passes only when the command exits `0` and the output matches `EXPECT:`.
- Output is limited to 1 MiB. Longer output fails. It is never cut down to make it pass.
- After a pass, the checker writes evidence. The evidence starts with a SHA-256 hash of `CHECK:`, `EXPECT:` and `CWD:`.
- If someone changes the gate later, the hash no longer matches. The old evidence then counts as not met.

## Scripts

- `scripts/lib/gates.mjs`: the shared core. It reads and writes the gate files ("ledgers"). It also holds the hash and evidence logic, finds pipelines under `.unlazy/<scope>/`, writes files atomically, locks files, and handles file ownership claims (`OWNS:`).
- `scripts/gate-check.mjs`: the main command line tool.
  - `--status` only reports. It is the only mode that never runs commands.
  - Default mode runs commands that were already approved. For a command with no approval, it prints the full command and does not run it. It is not a dry run: once a command is approved, default mode runs it.
  - `--approve` approves each exact pending command, then runs it.
  - `--reverify` runs every gate again, also gates already marked done.
  - `--jobs N` runs up to N checks at the same time. The default is 1.
  - `--scope`/`--leaf` with `--claim`/`--release` take and give back file ownership for parallel work.
  - Exit codes: `0` all met, `1` not met or handoff, `2` usage, parse or system error, `3` ownership conflict.
- Each check runs inside `lib/check-supervisor.mjs`. `EXPECT:` patterns run in `lib/regex-worker.mjs`, with limits. On Windows, a timeout kills the whole process tree (`lib/process-tree.mjs`).
- Shell order: `--shell`, then `UNLAZY_SHELL`, then the system default. Checks use the current `PATH`.
- Approvals are stored outside the repo: `~/.unlazy/approved`, or `UNLAZY_APPROVAL_DIR`. An approval is tied to the ledger, gate, command, expected text, working folder, shell, timeout, output and pattern limits, platform and full `PATH`. A change to any of these needs a new approval.
- `scripts/gate-lint.mjs`: finds weak gates. It only gives advice and never runs commands. `--strict` makes warnings fail. `--json` gives JSON output. Exit codes: `0` ok, `1` strict findings, `2` usage or parse error.
- `scripts/lib/dispatch.mjs` and `scripts/dispatch-check.mjs`: record groups of agents started together ("launch waves"). Subcommands: `open`, `start`, `seal`, `return`, `abandon`, `status`. `gate-check --scope` combines gates and waves into one result: `ALL MET` or `HANDOFF REQUIRED`.
- `scripts/stop-hook.mjs`: a Claude Code Stop hook. It reads the same gate and wave state and never runs commands. While work is not done, it blocks the agent from stopping. After 6 blocks in a row with no real progress in gates or waves, it lets the agent stop. Edits that change only metadata do not count as progress. Its state is kept per session.
- `scripts/install-hooks.mjs`: installs the hook. Default target: `.claude/settings.local.json`. Options: `--shared` (project `.claude/settings.json`), `--global` (`~/.claude/settings.json`), `--scope ID`, `--uninstall`. It writes atomically and keeps a backup named `<settings-file>.unlazy.bak`.
- Tests run the real scripts in temp folders, with a temp approval folder. Tests must never touch the user's real settings.

## Rules from CONTRIBUTING.md

- A change to the gate file format must update the parser, checker, hook, templates, references and tests together.
- Fail closed. A broken ledger, a ledger with no gates, a repeated gate id, or an empty abandon reason must never give `ALL MET`. It must not let the Stop hook allow a stop without a message. The one exception: the security rules may require an allow with a diagnostic message.
- An abandoned gate is a handoff, not success. The checker exits `1`.
- Treat `CHECK:` lines as code. Do not weaken approval, the reset of approval after a change, or the rule that `--status` and the Stop hook never run commands.
- Use only Node 16 APIs. Add no dependencies. When you change shell, path, line ending, file lock or installer code, test on Windows, macOS and Linux.
- The installer must keep the user's other settings. It checks the settings file shape, writes atomically, and removes only unlazy's own hooks.
- Every script fix needs a test that fails before the fix. CONTRIBUTING.md lists the edge cases to cover.
- Before you finish, run syntax checks and the skill validator.
- `SKILL.md` frontmatter has only `name` and `description`. The description is in third person and lists the trigger phrases. Keep `agents/openai.yaml` in sync. Add no icon paths without real image files.
- Write skill text as direct instructions. Keep the main steps in `SKILL.md`. Put details in files under `references/` that `SKILL.md` links to.
- Do not use em dashes or en dashes. Use a hyphen, a colon, or a new sentence.
- When behavior that users see changes, update `CHANGELOG.md` under the unreleased version.
- A claim about behavior or research needs an exact source. Do not add new benchmark numbers without the files needed to reproduce them (see `research/validation-protocol.md`).
