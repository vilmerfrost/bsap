# CLAUDE.md: `bsap` v2.5.2

Build with Blood 0.0.26. Check `bsap --version`, `bsap list --help` and `bsap list . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

On APFS, `clone` scans the source and checks the staged directory clone before publishing. Only `--trust-cache` skips scanning ordinary names. Check links even then. `--skip GLOB` and Linux use the filtered per-file path. Only `create` reads `.bsapallow`. Git supplies matching tracked rule files from the commit. Keep these exceptions out of includes and the pool.

`bsap list [repo]` defaults to the current checkout. Try `bsap list --filter login --branch fix --limit 10 --json`.
`--filter` searches the path, branch or primary checkout name. `--branch` searches only branch names.
Both match case-insensitive substrings. Branch globs such as `'topic/*'` keep Git's pattern rules.
Both filters apply before the positive limit, in Git order. JSON reports `total` matches and `shown` rows, with `count` retained as an alias for `shown`.
Unknown, incomplete or repeated list options exit 2.

Git-prunable or missing worktrees are marked stale. A merged branch has a tip reachable from the primary worktree HEAD. This does not imply a clean working tree. `--include`, `--allow` and `--skip` remain repeatable where supported.

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you write
   Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` in `main.blood` and tests only, functions of 450 lines or less.
3. Gate: `blood check && blood lint && blood test`, a release build, `./bsap torture-check --all` (`18/18`), then
   `bsynth scan --repo . --json`. No findings.
4. `bcow`, `bsafe` and `btelemetry` are `.Git` dependencies at fixed commits. After a change of `rev` run `blood pkg lock` and update README.md.
5. [README.md](README.md) changes with the behavior, in the same commit.
