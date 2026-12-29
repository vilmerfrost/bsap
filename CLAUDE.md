# CLAUDE.md: `bsap` v2.5.0

Build with Blood 0.0.26. Check `bsap --version`, `bsap list --help` and `bsap list . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

Cloning moves file names into the copy queue after the hard-link check. Paths still pass the fence and are resolved again before copying.

`bsap list` defaults to the current checkout. `bsap list --branch 'topic/*' --limit 10 --json` applies a Git branch pattern before the positive limit. `total` counts matching worktrees and `count` counts those shown. Git-prunable or missing worktrees are marked stale. A merged branch has a tip reachable from the primary worktree HEAD. This does not imply a clean working tree. `--include`, `--allow` and `--skip` remain repeatable where supported.

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you write
   Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` in `main.blood` and tests only, functions of 450 lines or less.
3. Gate: `blood check && blood lint && blood test`, a release build, `./bsap torture-check --all` (`15/15`), then
   `bsynth scan --repo . --json`. No findings.
4. `bcow`, `bsafe` and `btelemetry` are `.Git` dependencies at fixed commits. After a change of `rev` run `blood pkg lock` and update README.md.
5. [README.md](README.md) changes with the behavior, in the same commit.
