# AGENTS.md: `bsap`

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide ffi` and
`blood guide list`, and `blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Layout

| File | Holds |
|---|---|
| `src/main.blood` | The only `provide { std.sys.Host }` outside tests |
| `src/cli.blood` | Arguments, reports, exit status |
| `src/worktree.blood` | `create`, `remove`, `list` |
| `src/pool.blood` | `warm`, `claim`, `status`, `gc` |
| `src/copy.blood` | The fenced copy and `clone` |
| `src/verify.blood` | Hashes clones and fills in the index |
| `src/setup.blood` | Staging folders, their lock files and the cleanup after a crash |
| `src/git.blood` | The only place that starts git |
| `src/lab.blood`, `src/torture.blood`, `src/torture_guards.blood` | The torture suite |
| `package.blood`, `package.lock` | `bcow` and `bsafe` as `.Git` dependencies at fixed commits, each with `caps: [.Fs]` |

## Rules for changes

- **0% Python.** Blood only: no other language, wrapper or test script.
- Functions stay at 450 lines or less, with the smallest `needs` that works.
- Every name passes `bsafe` before `bcow` opens it. No other code copies file content.
- `policy` in `src/copy.blood` is the only place that makes a `FencePolicy`: `allow_env_examples` is on, and `--allow` becomes
  `allow_exact_paths`. An allowed path opens that one file, never a folder or the source of a clone.
- `take_branch`, `drop_branch` and the `HEAD` of a new worktree belong under `lock_branches`. Take it before the pool lock, never after.
- Nothing appears at a destination except by `publish`, one rename.
- `sweep` removes a folder only if its lock file is free and carries the same name.
- What bsap writes into an index is a hint for git; git's own refresh always runs after it.
- Counts are measured. A byte copy is never reported as a clone, and a check that cannot run fails.
- Time limits in tests are hang watchdogs of 5000 ms or more. Report speed, do not assert it.
- `BSAP_TORTURE_STOP_AT=<step>` kills bsap at a step: `staging`, `registered`, `cloned`, `claimed`, `ready`, `published`. Only the
  torture suite sets it. A new step needs a line in check 6.
- No personal paths, private names or real secrets.
- README.md changes with the behavior, in the same commit.

## Before you commit

```sh
blood check && blood lint && blood test
blood build --release -o ./bsap && ./bsap torture-check --all   # 15/15
bsynth scan --repo . --json                                    # 0 hazards
```

Checks do not depend on each other; `--only N` runs one, so they can run side by side.
