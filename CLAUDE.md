# CLAUDE.md: `bsap`

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you write
   Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` in `main.blood` and tests only, functions of 450 lines or less.
3. Gate: `blood check && blood lint && blood test`, a release build, `./bsap torture-check --all` (`15/15`), then
   `bsynth scan --repo . --json`. No findings.
4. `bcow` and `bsafe` are `.Git` dependencies at fixed commits. After a change of `rev` run `blood pkg lock` and update README.md.
5. [README.md](README.md) changes with the behavior, in the same commit.
