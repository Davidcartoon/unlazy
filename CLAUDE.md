# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`unlazy` is an agent skill (`SKILL.md`) plus zero-dependency Node scripts that enforce it: a gate ledger checker, a linter, a dispatch-wave recorder, a Claude Code Stop hook, and its installer. The prose (`SKILL.md`, `references/`, `templates/`) and the scripts are one contract.

## Commands

No install step. Node >= 16, no runtime or dev dependencies.

```text
npm test                                   # full suite (7 test files, run in sequence)
node tests/run-tests.mjs <substring>       # one test file, filtered by test name
node tests/dispatch-tests.mjs <substring>  # name filter also works here
node tests/lint-tests.mjs <substring>      # and here
node tests/self-check.mjs                  # structural checks on scripts, templates and SKILL.md links
node scripts/gate-check.mjs --help         # current checker CLI
```

`hardening-tests`, `stress-tests` and `contract-tests` take no filter. CI (`.github/workflows/test.yml`) runs `npm test` on Ubuntu, Windows and macOS with Node 16, 20 and 24, plus a pinned Windows Node 22.14.0 / libuv 1.49.2 job.

## Architecture

- `scripts/lib/gates.mjs` is the shared core: ledger parser (`parseGates`/`formatDocument`), definition digests and evidence classification, scope discovery under `.unlazy/<scope>/`, atomic writes, file locks, and `OWNS:` lease claim/release with conservative glob overlap.
- `scripts/gate-check.mjs` is the CLI over that core. Modes: `--status` (never executes), normal (executes only already-approved oracles, otherwise prints the resolved command), `--approve`, `--reverify`, `--scope`/`--leaf` with `--claim`/`--release`, and `--jobs N`. Each check runs through `lib/check-supervisor.mjs`; `EXPECT:` regexes run in `lib/regex-worker.mjs` with limits; Windows timeouts kill the process tree via `lib/process-tree.mjs`.
- Approval records live outside the repo (`~/.unlazy/approved` or `UNLAZY_APPROVAL_DIR`) and bind ledger, gate, command, expectation, CWD, shell, limits, platform and full `PATH`.
- `scripts/lib/dispatch.mjs` + `scripts/dispatch-check.mjs` record native launch waves (open, start, seal, return, abandon). `gate-check --scope` combines ledgers and waves into `ALL MET` / `HANDOFF REQUIRED`.
- `scripts/stop-hook.mjs` reads the same ledger and dispatch state without executing checks, blocks Claude Code's Stop while work is unmet, and releases after six blocks with no semantic progress (state is session-keyed). `scripts/install-hooks.mjs` writes it into Claude settings atomically, with a `.unlazy.bak` backup.
- Tests spawn the real scripts in temp sandboxes with a temp approval dir. They must not touch real user settings.

## Rules from CONTRIBUTING.md

- A ledger-format change updates parser, checker, hook, templates, references and tests together.
- Fail closed: malformed or zero-gate ledgers, duplicate ids, or blank abandonment reasons must never become `ALL MET` or a silent Stop allow. Abandonment is a non-successful handoff (exit `1`).
- Treat `CHECK:` as code. Do not weaken approval binding, approval invalidation, or the non-executing `--status`/Stop behavior.
- Node 16 APIs only, zero dependencies. Test Windows, macOS and Linux when changing shell, path, newline, file-lock or installer code.
- Script changes need a regression test that fails before the fix.
- `SKILL.md` frontmatter holds only `name` and `description`; keep `agents/openai.yaml` aligned.
- No em dash or en dash in prose. Use a hyphen, colon or sentence break.
- Update `CHANGELOG.md` under the unreleased version when user-visible behavior changes.
- Behavioral or research claims need an exact source; no new benchmark ratios without reproducible artifacts (see `research/validation-protocol.md`).
