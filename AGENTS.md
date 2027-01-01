# AGENTS.md: `bsap` v2.8.0

## Temporary worktrees and snapshots

Use `bsap run DEST --timeout 2m -- CMD ARGS` to inherit both output streams and the child exit code.
Keep every argument after `--` literal. Close child stdin. A missing directory exits 4 and a timeout exits 124. A JSON receipt follows child stdout.
Store `--ttl` creation and expiry in the registration's `bsap.json` in epoch milliseconds.
Filter `list --expired-only` before the limit. Use `prune-expired --dry-run` before deletion.
Skip main, spares, stale and locked rows. Refuse dirty trees unless forced. Protect nested registrations in both `remove` and `prune-expired`, even with `--force`.
Preview `would_remove` and `would_refuse` separately. Report all `removed` and `refused` paths and exit 4 on live refusals.
For `remove --delete-branch`, hold the branch lock, check ancestry against the primary HEAD,
then delete only the verified tip. Always protect main, master, HEAD, the primary symbolic HEAD target
(including bare repositories), other checkouts and rebase head names. Compare all these names without regard to case.
Resolve symbolic HEAD through Git in the common directory. A reftable HEAD file holds a placeholder.

Keep reusable `pool seed`, `pool status` and `pool prune` snapshots separate from single-use spares.
Key acquisition by commit and parsed rules. Restore only approved paths and keep Git refresh and execute checks.
`create --from-pool` falls back to the normal checkout. For `--share-cache` and `--share-venv`,
isolate mutable files before publication. Keep validated bin/python links to a trusted external installation.
Only `--share-venv` may copy `cacert.pem` below `site-packages/`. Check source and staged files with pinned reads.
Require UTF-8, at most 4 MiB, certificate delimiters and no `PRIVATE KEY` marker.
Probe the staged interpreter with isolated startup and no site hooks. Discard the checkout on startup failure.
Use `--handle` for compact bsafe receipts. Doctor reports pool health, expiry and stale registrations.
Checks 25–34 cover these paths and report cold and warm times. Checks 28 and 31 need python3 with venv.
Check 30 skips reftable only on Git without `--ref-format`. Check 31 needs default pip seeding.
Check 34 verifies nested checkout protection during forced pruning and direct removal.

Build with Blood 0.0.30. Check `bsap --version`, `bsap list --help` and `bsap list . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

On APFS, `clone` scans the source and checks the staged directory clone before publishing. Only `--trust-cache` skips scanning ordinary names. Check links even then. `--allow PATH`, `--skip GLOB` and Linux use the filtered per-file path. New APFS include directories use checked directory clones. Fall back for links or fenced names.
Prepare one `bsafe.fence.CompiledFence` per operation. Keep literal skips in a set. Check skipped names and hard-link aliases without allowances.
Use `bcow.clone_dir_fast` only for private APFS staging. Accept only a checked native result. Compare the filtered walker with `bcow.clone_tree` on a private link-free fixture.
Pin parent directories for batches of siblings. Check aliases under fenced and skipped folders when hard links are queued.
Keep relative Git pointers only inside the copy. Count only sparse files left after reapply. Preserve read-only directories and support forced removal.
Show up to three secret and link paths per category in text. Keep successful setup cleanup local. GC releases the claim lock before deleting trees.
Preserve the 64 KiB fallback buffer after hashing. GC must leave empty staging directories alone.
`cow_supported` describes capability. `copy_method` comes from measured file counts. Persist these before publishing.
Pool status and claim return warm measurements or `unknown` with null counts for old spares. Keep the claim lock through the staging rename.
`create` and `pool warm` let Git supply matching tracked rule files from the commit. Keep `.bsapallow` out of includes and clones.
Match the parsed rules at warm, status and claim. Legacy spares match only empty rules. Invalid or symlinked rules exit 2 before publication.

`bsap list [repo]` defaults to the current checkout. Try `bsap list --filter login --branch fix --limit 10 --json`.
`--filter` searches the path, branch or primary checkout name. `--branch` searches only branch names.
Both match case-insensitive substrings. Branch globs such as `'topic/*'` keep Git's pattern rules.
Use `--stale`, `--merged` and `--kind main|worktree|spare` together or separately. All filters apply before the positive limit in Git order.
JSON includes the primary `repo` path and `head` commit even for an empty selection.
Use `bsap list --active-only --branch 'lane/*' --locked --compact` for one line per live locked checkout.
Use `--unlocked` for the other lock state. `--lane red` selects `red`, `lane/red` and branches under `lane/red/`.
Git lock state and liveness are independent. A missing, prunable or invalid linked checkout is stale even when locked.
JSON counts `total` after the branch, lane, lock, kind, search, expiry, stale and merge filters. Then `--active-only` removes
`skipped_stale` entries. The limit removes `coverage.omitted` more. The rest are `shown` (also `count`).
`coverage.scanned` counts all Git rows. `coverage.excluded` counts all filter exclusions.
Rows include `path`, `canonical_path`, `branch`, `head`, `is_main`, `is_locked`, `is_prunable`, `is_active`
and `mtime_ts` (directory modification time in Unix seconds, null when unavailable).

Use `bsap create . ../jobs/red/tree -p --branch lane/red --progress --json` to create missing parents.
Without `--parents` (`-p`), a missing parent exits 2. A bad base or taken branch fails before directory creation.
Use `--from REF` without `--branch` for a detached checkout of an existing branch. Progress goes to stderr.
Before publication, `create` restores the committed owner execute bit even when `core.fileMode=false`.
It verifies regular files and execute bits against the final Git index and included source files.
`bsap doctor [directory]` probes Git and native cloning. A missing path exits 1 (`missing_path`).
An existing file exits 2 (`usage`). macOS APFS uses clonefile. Linux needs FICLONE.
On ext4 without reflinks, choose `--allow-fallback` to permit byte copies.

Unknown, incomplete or repeated list options exit 2. Use `bsap list --help` or `bsap pool claim --help` for command syntax.
Usage errors give a one-line help hint on stderr. JSON errors stay on stdout. A `branch_taken` error includes `branch`, `reason` and `hint`.
A `pool_empty` error includes `base`, `pool_dir`, `other_base` and `hint`. A claim selects the oldest HEAD spare with every requested
`--include PATH`, matching `.bsapallow` rules and every untracked `--allow PATH`. Missing includes or mismatched rules exit 3. Unavailable untracked allowances exit 2.

Git-prunable or missing worktrees are marked stale. A missing locked spare keeps its kind and managed status.
A merged linked branch has a tip reachable from the primary HEAD, including a bare repository's HEAD. This does not imply a clean working tree. `--include`, `--allow` and `--skip` remain repeatable where supported.

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide ffi` and
`blood guide list`, and `blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Layout

| File | Holds |
|---|---|
| `src/main.blood` | The only `provide { std.sys.Host }` outside tests |
| `src/cli.blood` | Arguments, reports, exit status |
| `src/worktree.blood` | `create`, `remove`, `list` |
| `src/lifecycle.blood`, `src/handles.blood` | Child execution, expiry, branch deletion and handles |
| `src/snapshots.blood`, `src/sharing.blood` | Reusable snapshots and cache isolation |
| `src/pool.blood` | `warm`, `claim`, `status`, `gc` |
| `src/copy.blood`, `src/directory.blood` | The fenced copy, APFS directory clones and link checks |
| `src/patterns.blood` | Root-relative config exceptions and skip globs |
| `src/verify.blood`, `src/verify_files.blood` | Hash clones, seed the index and verify the staged checkout |
| `src/destination.blood`, `src/doctor.blood` | Parent creation and rollback, Git and filesystem diagnostics |
| `src/setup.blood` | Staging folders, their lock files and the cleanup after a crash |
| `src/git.blood` | The only place that starts git |
| `src/lab.blood`, `src/torture*.blood` | The torture suite |
| `package.blood`, `package.lock` | Pinned `bcow` 0.3.0 (`.Fs`, `.Scheduler`, FFI), `bsafe` 0.4.0 (`.Fs`) and `btelemetry` 0.4.0 (`.Clock`, `.Env`, `.Fs`, FFI) |

## Rules for changes

- **0% Python.** Blood only: no other language, wrapper or test script.
- Functions stay at 450 lines or less, with the smallest `needs` that works.
- By default every source name passes `bsafe` before `bcow` opens it. The filtered path checks hard-link identities before copying and verifies each leaf on its open descriptor.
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
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
blood build --release -o ./bsap && ./bsap torture-check --all   # 34/34
bsynth scan --repo . --json                                    # 0 hazards
```

Checks do not depend on each other; `--only N` runs one, so they can run side by side.
