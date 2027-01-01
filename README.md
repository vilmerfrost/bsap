# bsap v2.8.0

## Quick start for agents

Start with `bsap list . --json`. Use `bsap --version` to check the installed build and `bsap list --help` for syntax. In managed repositories follow the local runner and approval rules. In other repositories, run the CLI directly. A missing command exits 2.

Use `bsap pool status . --json` before claiming a spare. Exit 3 means no spare matches HEAD, `.bsapallow` and the requested includes, 4 means refusal, 5 means the volume cannot clone and 124 means a `run` timeout. Choose `--allow-fallback` only when a byte copy is acceptable.

Use plain `bsap clone` for a checked copy. Reserve `--trust-cache` for a dependency cache you have already checked for secrets.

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

> **Inspired by [rtzll/sap](https://github.com/rtzll/sap)** by Christian Rotzoll (MIT), which showed that APFS clones make
> git worktrees nearly free. `bsap` is an independent program in the same spirit, written from scratch on
> `bcow` and `bsafe`. Its license is in [LICENSE](LICENSE), the notice of `sap` in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Git worktrees and folder copies that share their disk blocks with the original until one side changes. Pure Blood
`0.0.30`. Only `--share-venv` and its torture checks need Python. macOS (APFS `clonefile`) and Linux (`FICLONE`).

```sh
bsap create . ../fix-login --branch fix/login --include node_modules
bsap pool warm . --count 4 && bsap pool claim . ../agent-1 --branch agent/1
bsap clone fixtures /tmp/run-1/fixtures
```

- **Whole or not at all.** Work happens in a staging folder beside the destination. One rename publishes it.
- **Default protection.** `.env`, `*.pem`, `*.p12`, `credentials.json`, private keys and the other names that `bsafe` fences are
  not cloned, also under a second hard link or behind a symbolic link. A folder such as `.gnupg` or `.ssh` is refused as a
  source. `.env.example`, `src/credentials.ts` and `docs/credentials.md` do come along, and `--allow PATH` lets one more file in.
- **One branch, one worktree.** Two `bsap` processes that want the same branch at the same moment never both get it.
- **Right by content.** Each clone is hashed and compared with the commit. Uncommitted edits do not come along.
- **Honest numbers.** Clones and byte copies are counted apart. Without copy-on-write bsap stops with status 5,
  unless you pass `--allow-fallback`.

## Local telemetry

The CLI uses [btelemetry 0.4.0](https://github.com/vilmerfrost/btelemetry/tree/550f76d80d85b262344aac10eccbf5ebeb0be5d8).
Source builds need a C11 compiler for its peak RSS shim. The dependency has
`.Clock`, `.Env`, `.Fs` and FFI access. Each invocation logs a timestamp,
the tool and a known command name, the project basename, elapsed time, peak RSS,
stdout bytes, estimated tokens and exit code. It omits arguments, full paths and
output content.

Run `bloodtools stats --tool bsap` to read the local log. It defaults to
`$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or `~/.cache/bloodtools/telemetry.jsonl`.
Set `BLOODTOOLS_TELEMETRY_FILE` to a dedicated file in a trusted directory.
Project names can be sensitive. Set `BLOODTOOLS_TELEMETRY=0` or
`BLOODTOOLS_NO_TELEMETRY=1` to skip recording.

## Build

You need Blood `0.0.30`, a C11 compiler and Git 2.36 or newer. `bcow`, `bsafe` and `btelemetry` are Git dependencies at locked commits.
See [Dependencies](#dependencies).

```sh
blood pkg fetch && blood build --release -o ./bsap
```

## Temporary worktrees

```sh
bsap create . ../trial --branch trial --ttl 2h
bsap run ../trial --timeout 5m -- blood check
bsap list . --expired-only --json
bsap prune-expired . --dry-run
bsap prune-expired .
```

Durations use a positive integer followed by `ms`, `s`, `m`, `h` or `d`.
`run` passes arguments after `--` directly to the child. It closes child stdin and inherits stdout and stderr.
A missing working directory exits 4. Otherwise `run` returns the child status.
A timeout exits 124. With `--json`, a receipt follows any child stdout. Use a quiet command for a single JSON record.
Use `--handle` on worktree, pool, clone and doctor commands for a compact bsafe envelope.

A TTL stores `created_epoch_ms` and `expires_epoch_ms` in the worktree registration's `bsap.json`.
List reports `ttl_remaining` in milliseconds (null without a TTL) and `expired`.
Pruning is explicit. It skips locked, missing, permanent and main checkouts. Pruning keeps each branch.
A dry run exits 0 and separates `would_remove` from `would_refuse`. Live pruning processes every candidate.
It lists `removed` and `refused`, explains refusals in `diagnostics` and exits 4 if any path was refused.
Local changes, including ignored files, require `--force`. Both `remove` and `prune-expired` refuse to delete
a checkout that contains another registered worktree, even with `--force`. The diagnostic names the nested path.
`remove --delete-branch` requires the local tip to be reachable from the primary HEAD.
`--force` permits discarding changes and unmerged commits. Protection ignores case and covers `main`, `master`,
`HEAD`, the primary HEAD target (including bare repositories using files or reftable) and branches checked out or being rebased elsewhere.
A detached HEAD is refused. A moved tip survives.

## Reusable snapshots and shared directories

```sh
bsap pool seed . --ttl 1d --max-slots 4
bsap pool status . --json
bsap create . ../build --from-pool --share-cache target --share-venv .venv
bsap pool prune .
```

Seed builds a checked snapshot from HEAD under the common Git directory. The retention settings apply to
the repository's snapshot pool and persist across calls. Defaults are one day and four slots.
Seed and prune discard expired, damaged and excess slots. Status reports snapshot counts across commits.
The optional spare `--pool-dir` only changes the spare directory.
`--from-pool` matches the selected commit and parsed rules, then checks the files against Git.
A miss uses normal creation. JSON reports `pool_hit` and the installed `shared` directories.

Repeat `--share-cache DIR` for build outputs such as `target`, `.blood` and `node_modules`.
Relative paths start at the repository root and keep their layout. Absolute paths use the last component
in the checkout. Use fresh destinations and quiet sources. Fenced entries, hard links and escaping cache links
are refused. Regular files get isolated copies. Use `--allow-fallback` for volumes without native CoW.
`--share-venv DIR` checks the Python 3 version in `pyvenv.cfg` against the versioned interpreter in its
`home` directory and compares `bin/python` with that binary. An `executable` marker must resolve to the same interpreter. Use a trusted environment.
The versioned interpreter must live outside the source checkout, its Git metadata and the venv.
Verified `bin/python*` links and the Python 3.14 `bin/𝜋thon` alias use the installed interpreter so its relative libraries load.
Treat that shared interpreter as read-only. Files such as `pyvenv.cfg` and packages under `site-packages` are private.
Only `--share-venv` accepts `cacert.pem` under `site-packages/`, including pip's vendored certifi bundle.
Both the source and staged copy must be regular UTF-8 files of at most 4 MiB with PEM certificate delimiters
and no `PRIVATE KEY` marker. Other fenced PEM files still cause exit 4.
Before publication, bsap starts the cloned `bin/python` with `-I -S -B -c "import sys"`.
A failed start or a five-second timeout discards the staged checkout and exits 4.
Use the checkout's `bin/python` directly. Activation scripts and entry points can still contain absolute source paths.

## Commands

Every command takes `--json`. An unknown option is an error.

| Command | What it does |
|---|---|
| `create <repo> <dest> [--parents] [--progress] [--branch NAME] [--from REF] [--include PATH]... [--allow PATH]... [--ttl DUR] [--from-pool] [--share-cache DIR]... [--share-venv DIR]` | Makes a worktree |
| `run <dest> [--timeout DUR] -- <cmd> [args...]` | Run in an existing directory and return the child exit code |
| `prune-expired [repo] [--dry-run] [--force]` | Remove expired temporary worktrees |
| `remove <worktree> [--delete-branch] [--force]` | Remove a linked checkout and keep its branch by default |
| `list [repo] [--filter TEXT] [--branch TEXT] [--lane SLUG] [--locked\|--unlocked] [--compact] [--stale\|--active-only] [--merged] [--expired-only] [--kind KIND] [--limit N]` | Filter and count main, linked and spare worktrees |
| `pool warm <repo> --count N [--include PATH]... [--allow PATH]...` | Fills the pool up to `N` spares matching `HEAD`, `.bsapallow`, includes and allowed files |
| `pool claim <repo> <dest> [--branch NAME] [--include PATH]... [--allow PATH]...` | Hands over one spare |
| `pool seed [repo] [--ttl DUR] [--max-slots N] [--allow-fallback]` | Save a reusable snapshot |
| `pool status [repo]` | List spare readiness and snapshot counts |
| `pool prune [repo] [--ttl DUR] [--max-slots N]` | Remove expired, broken and excess snapshots |
| `pool gc <repo> [--max-age-hours N]` | Removes what crashed runs left and spares of that age (default 168 hours) |
| `clone <src> <dst> [--trust-cache] [--skip GLOB]... [--allow PATH]...` | Clones a folder without Git |
| `doctor [directory]` | Check Git, native cloning, snapshot health, expired worktrees and stale registrations |
| `torture-check [--all] [--only N]` | The 34 checks below |

`create`, `pool warm` and `clone` also take `--allow-fallback` and `--keep-external-links`. The spare commands (`warm`, `claim`, `status`, `gc`) take
`--pool-dir`; the default is `bsap-pool` in the shared `.git` folder.

| Exit status | Meaning |
|---|---|
| 0 | Done |
| 1 | Git or system failure, or a missing input path outside `run` |
| 2 | Wrong usage |
| 3 | No spare matching `HEAD`, `.bsapallow` and the requested includes |
| 4 | Refusal, including a missing `run` directory, failed venv probe or partial prune |
| 5 | No copy-on-write here |
| 124 | `run` exceeded its timeout |

With `--json` command errors before child execution include `{"ok":false,"error":"<code>","message":"...","exit":N}` on standard output.

`create --json` reports `files_cloned_cow`, `files_copied_fallback`, `files_written_by_git`, `secrets_skipped`, `elapsed_ms`,
`cow_supported`, `worktree_path`, `branch` and `base`, and names up to 50 skipped secrets and refused links.
The `root_identity` object gives canonical `source` and `destination` paths. `copy_mode` is `apfs_cow`,
`ficlone_cow`, `regular_copy`, `mixed` or `none`. `bytes_logical` counts retained file copies, excluding
Git writes. `cow_saved_bytes` counts the logical bytes copied by native clones, an estimate of bytes
that avoided a byte copy. Physical block allocation can differ.
`files_verified` counts regular files, including Git writes. A successful checkout reports
`file_count_matched` and `executable_modes_matched`. Git tracks the owner execute bit.
Included files retain all three execute bits. Missing files, unexpected regular files, collapsed
case variants or changed execute bits stop publication.
The text reports for `clone` and `create` show up to three paths per category. Only paths appear in the notes.

### Linux guests and copy reports

On Boat and other Linux guests, keep the pool and destination on the same filesystem.
Use these commands when a full byte copy is acceptable if the filesystem refuses `FICLONE`.

```sh
bsap pool warm . --count 1 --allow-fallback --json
bsap pool status . --json
bsap pool claim . ../worker --branch worker --json
```

For a single worktree, use `bsap create . ../worker --branch worker --allow-fallback --json`.
Omit `--allow-fallback` from `create`, `pool warm` or `clone` to require native cloning.
A claim moves an existing spare under the pool lock. It needs no fallback flag.
If two callers race for the last spare, one gets it and the other receives `pool_empty` (exit 3).

`cow_supported` reports the volume probe. `copy_method` describes the files retained after copying.
It is `ficlone` on Linux or `clonefile` on macOS for native copies, `byte_copy` for fallback only,
`mixed` for both, and `none` when neither counter advanced. Git writes have their own count.
Each status row and successful claim carries the original warm method, probe,
`files_cloned_cow` and `files_copied_fallback`. Older spares report `unknown` and null measurements.
A successful claim also reports `pool_dir`, `worktree_path`, `branch`, `base` and `spares_left`.

## What ends up in a worktree

- **Tracked files** come as clones when the source has the bytes of the commit. Git writes the rest: files you have edited,
  files missing in the source, symbolic links, and every file with a `filter` attribute such as Git LFS.
- **Branch.** `create --branch NAME` requires a new name. It starts at `--from REF` or `HEAD` without an upstream.
  `pool claim` can reuse an idle branch at the spare's commit. Omit `--branch` for a detached checkout.
- **Parents.** `create -p` resolves the existing prefix and opens each new directory without following links.
  On ordinary failure it removes only empty parents it created that still have the same file identity.
- **`--include`** copies ignored files or folders from the source as they are now. Naming a secret itself is refused.
- **Tracked secrets** are left out and marked `skip-worktree`, so `git status` stays clean. Use `--allow` to get one, or later
  in the worktree: `git update-index --no-skip-worktree -- PATH && git checkout -- PATH`.
- **Symbolic links** in includes and `clone` are kept when they are relative and stay inside. Links that lead outside are left
  out and counted in `links_refused`. `--keep-external-links` keeps absolute ones, except those that lead back into the source
  or to a secret. For a Python `.venv`, prefer `--share-venv` to check interpreter links and startup.
- **Submodules** stay empty and are reported. Sparse checkouts stay sparse. The plan skips source index entries marked
  `skip-worktree` and checks destination rules when Git supports `sparse-checkout check-rules`. Counts exclude clones removed by reapply.
- **Read-only includes** retain directory permissions. Use `bsap remove <worktree> --force` to remove them and discard changes.
- **Hooks** do not run.

### Repository exceptions for tracked rules

`create` and `pool warm` read `.bsapallow` from the source checkout. List only reviewed, public rules whose names
trigger the secret fence. For example, a repository that documents secret detection can use

```text
# Public detection rules
config/rules/secrets.toml
docs/**/secret.yaml
```

Use one case-sensitive path or glob per line, relative to the repository root. Blank lines and lines
starting with `#` are ignored. Use a regular UTF-8 file up to 64 KiB without symbolic or hard links.
Absolute paths, `..` components, backslashes and drive prefixes are invalid.

Git writes the matching regular file from the selected commit and leaves its index entry active.
Only fenced config filenames containing `secret` qualify. Environment files, private keys, protected
credential directories and other high-risk names still need an exact `--allow PATH`. The two options
can be used together. Repository patterns never admit untracked files, even in an `--include`.
`clone` ignores these patterns. Invalid or symlinked rule files cause `create`, `pool warm` and
`pool claim` to exit 2 without publishing a worktree or consuming a spare.

### Directory clones

On APFS, `create` and `pool warm` also try a checked directory clone for a new include directory.
A merge with tracked files, a fenced entry, a link or a special file uses the per-file path.
Each operation prepares a single `bsafe.fence.CompiledFence` and a set of literal skips.
Glob skips keep their component and path rules. The per-file path pins parent directories for batches of siblings and checks each open file before copying.
When a file has hard links, the walker also checks identities under fenced and skipped directories in the copy.
It rejects absolute Git pointers and relative pointers that escape the copy. Relative pointers within the copy stay intact.

```sh
bsap clone fixtures ../checked --skip '**/*.map' --json
bsap clone node_modules ../deps --trust-cache --json
```

On APFS, `clone` checks source names with `bsafe` before calling `bcow.clone_dir_fast` in private staging.
It accepts only a native directory clone. It checks the staged result again before publishing, so a newly added
secret or escaping link cannot slip through. The source must exist and the destination must be
a new name outside the source, with an existing parent.

**Only use `--trust-cache` for pre-verified caches.** It skips the APFS secret scan and can copy
secrets. It still checks the root, rejects symlinked paths and inspects staged directory entries
for escaping links. It conflicts with `--keep-external-links`. JSON reports `directory_clone` and
`bytes_measured`. Trusted directory clones count files, but skip individual size lookups.
For these clones `bytes_measured` is false and `bytes_logical` is zero.

`--allow` and `--skip` always select the fenced per-file copy, even with `--trust-cache`.
Linux and entries that need filtering also use this path. The parallel batches verify each open file against the walk. A bulk `bcow.clone_tree` cannot perform that identity check. Linux tries
`FICLONE` and requires `--allow-fallback` for a byte copy. A skip pattern without a slash
matches names at any depth. Other skip patterns and all repository patterns match from the root.
`*` and `?` match within a component. A whole `**` component spans zero or more components.

`clone` keeps permission bits and leaves out sockets, devices and `.git` files that point at another worktree by an absolute path.

## What counts as a secret

The names that `bsafe` fences, in any case and at any depth. `bsap` turns on its `allow_env_examples`, so `.env.example`,
`.env.sample` and `.env.template` come along. Every report counts what was left out in `secrets_skipped`.

```sh
bsap create . ../deck --branch deck --allow talk/slides.key
```

- **`--allow PATH`** lets one file in although its name is fenced. Give the exact path from the top of the source, case included,
  and repeat the option for more files. It takes no folders and no patterns. A path that would change nothing is an error.
  An allowance never extends to other hard links. Skipping the file or a parent folder still hides the file and its aliases.
- In `create` and `pool warm` the file is tracked, or lies in an `--include`. `pool claim` writes a tracked file from the commit; a file
  from an include has to be allowed when the pool is warmed. A spare keeps what it was warmed with, and `claim --json` lists it in `allow`.
- **`clone` looks at its source too.** It refuses a folder of secrets, one inside such a folder, and a link to one, before it copies
  anything; `--allow` does not change that. `config` is left out of a clone of `.kube`, as it is in a clone of the folder above.

## The pool

A spare is a finished worktree at `HEAD`, locked against `git worktree prune`. `claim` holds the pool lock only while it moves
one spare out with a rename, so two callers never get the same one. Warm the pool again after a commit
or a change to the source checkout's `.bsapallow` patterns. A claim cannot leave its volume.
Put `--pool-dir` on the volume of the destinations.

`pool claim` checks the current patterns against the digest saved at warm time. Blank lines and comments
do not affect the match. Older spares without a digest match only an empty or absent pattern list.
`pool status --json` counts matching spares in `ready` and other spares at HEAD in `other_patterns`.
If no spare matches, claim exits 3. Garbage collection can still remove spares with outdated rules.

For example, `bsap pool claim . ../worker --include deps --include tools` requires both directories on one spare.
Unrequested extras stay on the spare. The claim reports them. A tracked allowance can come from the commit.
Warm and claim inspect the current commit's folder. Garbage collection moves expired spares into one locked staging
folder and releases the claim lock before deleting their Git metadata and files. Only recovery needs to scan all registrations.
When pruning empty commit folders, `pool gc` leaves hidden staging folders alone so pending claims can finish.

With `--branch`, `create` and `claim` also hold one branch lock for the whole repository, from the final branch check until
the worktree is in place. The others wait up to 30 seconds and then find the branch taken. The kernel drops the lock when its
process ends, so a crash leaves no stale lock. Git itself does not know this lock: `git worktree add` can still race with `bsap`.

A repository lock serializes Git worktree registration so concurrent creates can safely use the same basename. Cloning runs outside that lock. Concurrent attempts to publish the same destination still have only one winner.

After a crash the next `create`, `claim`, `remove` or `gc` in that repository cleans up; `clone` does so for its destination
folder. A lock file held by the running process tells a live setup from a dead one. If the process died after the rename,
the worktree is complete and only its lock is taken off. A branch made just before a crash can remain. Recover with `create --from NAME` or choose a new branch.

## Speed

One Mac with an M5 and 10 cores, macOS 27, Git 2.98. One machine, not a benchmark suite.

| Repository | `bsap create` | `git worktree add` | `bsap pool claim` |
|---|---:|---:|---:|
| 1,536 files, 384 MB | 0.20 to 0.25 s | 0.38 to 0.55 s | 14 ms |
| 15,000 files, 0.7 MB | 2.0 to 2.3 s | 0.7 to 0.8 s | 16 ms |

**With many tiny files git is faster**: opening each path without following links costs more than the bytes. There bsap
saves disk space, and the pool saves the waiting. On an APFS volume of its own a clone of 10 MiB took 52 KiB, a byte copy
10,304 KiB (torture check 12).

## Limits

- The checks look at names and at the moment of the copy. A secret under a harmless name is cloned.
- `create` and `pool` judge paths from the top of the repository. The folders above the repository do not count.
- Use a quiet source for `--include` and `clone`. The per-file copy checks files individually and can fail if one changes during the run.
- Owners, ACLs and special mode bits are not promised.
- Tested on macOS with APFS and HFS+. Linux ext4 without reflinks supports explicit byte fallback.
  Strict clones on that filesystem return exit 5. Windows is not supported.

## Torture checks

`./bsap torture-check --all` runs the built program against real repositories, processes and disk images. A check that
cannot run counts as failed. On Linux, set `TMPDIR` to a directory on a quiet, dedicated filesystem
with reflinks enabled, such as Btrfs or XFS. The disk check compares volume-wide `df` readings, so
other writes can distort the result. Checks 28 and 31 need `python3` with `venv`. Check 31 also needs pip bundled with venv. The refusal and fallback checks also need writable `/dev/shm`.

1. Native clones, no byte copies
2. Strict mode on a volume without clones
3. Edits on both sides stay apart, also one that keeps its size and time
4. Byte fallback with a buffer of at least 64 KiB after hashing a one-byte file
5. Links that escape, and a folder that changes places with a link, atomically and all the time, during 20 clones
6. `SIGKILL` at 10 points of `create`, `claim` and `clone`
7. Races of claims for the same spare and copy measurements through warm, status and claim
8. Case and Unicode in names
9. Submodules, line endings and filters
10. Secrets in includes, in the commit, and under hard links even when a glob skips the fenced name
11. Refusals, other volumes, and six creates for one place
12. Disk use on a fresh APFS volume on macOS or the selected temporary volume on Linux
13. Folders of secrets as the source of a clone, by name, through a link and as `.`
14. 28 races of two processes for one branch: `claim`, `create`, and one of each
15. Harmless names that look like secrets, and `--allow`
16. Checked and trusted directory clones, copy isolation, skip globs, escaping links and invalid targets
17. Committed rules in create, warm and claim, index flags, CLI exceptions, invalid rules and blocked secrets and links
18. Worktree filters, limits, text and JSON agreement, and invalid list options
19. Hard links under fenced and skipped folders, overlapping allowances and skips, and relative Git pointers
20. Sparse clone counts, read-only dependency directories and forced removal
21. Mixed spares, multiple include requirements, untracked allowances and garbage collection that preserves staging folders
22. Missing spares, bare repositories, structured errors, scoped help and example paths
23. Missing doctor paths, parent creation, early branch and base refusals, copy measurements, progress and execute bit repair with `core.fileMode=false`
24. Active and stale counts, lane boundaries, lock filters, compact rows and platform help

25. Run in a directory with exact output, child status, timeout and missing path checks
26. Expiry filters, dry run, dirty refusal, clean pruning and stale registrations
27. Merged, unmerged, protected and multiply checked out branches
28. Cold miss, warm hit, in-place mutation isolation, incompatible venv and snapshot expiry
29. Mixed-case protected, active and rebasing branch names
30. Bare trunk protection with files and reftable (skip reftable only when Git lacks `--ref-format`)
31. Default pip venv, interpreter links, isolated packages, CA bundles and private key refusal
32. Interpreter startup failure and cleanup before publication
33. Mixed clean and dirty expiry decisions in previews, JSON, text and handles
34. Nested checkout and unsaved data preserved during forced expiry and direct removal

## Dependencies

`package.lock` pins the hash of each Git dependency. `bcow` uses 0.3.0. `bsafe` and `btelemetry` use 0.4.0. `bsafe` receives `.Fs`. `bcow` receives `.Fs`, `.Scheduler` and FFI for parallel clones.

| Package | Commit | For |
|---|---|---|
| `bcow` | `f28baa02a8dd3a4c9e85d8f3233e2f0e7037311e` | File clones and the macOS directory syscall (`allow_ffi: true`) |
| `bsafe` | `5909e486fe6172e4fce9e4db148a1c7afb95220c` | The names of secrets, and paths without links |
| `btelemetry` | `550f76d80d85b262344aac10eccbf5ebeb0be5d8` | Local CLI metrics and peak RSS |

To build from other places, change `url` in `package.blood` and run `blood pkg update`.

MIT license.

## Release measurements

On macOS arm64 with APFS, five runs per mode cloned 100 packages of 50 small JavaScript files
each into fresh destinations. Median wall time includes launching the release binary with `--json`.
Each result was compared with the source after timing.

| 5,000 files | Median wall time |
|---|---:|
| 2.5.0 | 415.0 ms |
| 2.5.1 checked | 74.3 ms |
| 2.5.1 `--trust-cache` | 40.3 ms |

One trusted run each took 125.1 ms for 10,000 files and 1,402.5 ms for 120,000 files.
APFS still processes the directory entries. One syscall does not give constant-time cloning.

### Earlier releases

Clone 2,200 eight-byte files with long names into a fresh destination using `--allow-fallback --json`. The Mac used APFS clones and Linux used the ext4 byte fallback. Both builds used Blood 0.0.26. Each cell gives the median of seven runs from 2.0.0 to 2.5.0. Wall time includes process launch and the timing utility. Peak RSS comes from `/usr/bin/time -l` on macOS and GNU time on Linux.

| Host | Wall time (ms) | Peak RSS (KiB) |
| --- | ---: | ---: |
| macOS arm64 | 268.495 → 255.196 | 4992 → 4848 |
| Linux x86_64 | 99.712 → 85.610 | 3968 → 3840 |

Median Mac user plus system CPU increased from 1.68 s to 1.78 s. The profiler did not report allocation counters for this workload. Timings depend on host load.
