# AGENTS.md: `bsap` v2.5.2

Build with Blood 0.0.26. Check `bsap --version`, `bsap list --help` and `bsap list . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

On APFS, `clone` scans the source and checks the staged directory clone before publishing. Only `--trust-cache` skips scanning ordinary names. Check links even then. `--skip GLOB` and Linux use the filtered per-file path. Only `create` reads `.bsapallow`. Git supplies matching tracked rule files from the commit. Keep these exceptions out of includes and the pool.

`bsap list [repo]` defaults to the current checkout. Try `bsap list --filter login --branch fix --limit 10 --json`.
`--filter` searches the path, branch or primary checkout name. `--branch` searches only branch names.
Both match case-insensitive substrings. Branch globs such as `'topic/*'` keep Git's pattern rules.
Both filters apply before the positive limit, in Git order. JSON reports `total` matches and `shown` rows, with `count` retained as an alias for `shown`.
Unknown, incomplete or repeated list options exit 2.

Git-prunable or missing worktrees are marked stale. A merged branch has a tip reachable from the primary worktree HEAD. This does not imply a clean working tree. `--include`, `--allow` and `--skip` remain repeatable where supported.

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
| `src/copy.blood`, `src/directory.blood` | The fenced copy, APFS directory clones and link checks |
| `src/patterns.blood` | Root-relative config exceptions and skip globs |
| `src/verify.blood` | Hashes clones and fills in the index |
| `src/setup.blood` | Staging folders, their lock files and the cleanup after a crash |
| `src/git.blood` | The only place that starts git |
| `src/lab.blood`, `src/torture*.blood` | The torture suite |
| `package.blood`, `package.lock` | Pinned Git dependencies for `bcow` and `bsafe` (`.Fs`) and `btelemetry` (`.Clock`, `.Env`, `.Fs`, FFI) |

## Rules for changes

- **0% Python.** Blood only: no other language, wrapper or test script.
- Functions stay at 450 lines or less, with the smallest `needs` that works.
- By default every source name passes `bsafe` before `bcow` opens it. The filtered path checks hard links before queuing files and resolves each path again before copying.
- Keep `--trust-cache` opt-in. Never publish an escaping link. Report `bytes_measured: false` when a trusted directory clone skips file sizes.
- Read `.bsapallow` as a pinned regular file. Only tracked regular files with secret-like config names qualify. Environment files, keys and credentials in protected folders still require exact CLI approval.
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
blood build --release -o ./bsap && ./bsap torture-check --all   # 18/18
bsynth scan --repo . --json                                    # 0 hazards
```

Checks do not depend on each other; `--only N` runs one, so they can run side by side.
