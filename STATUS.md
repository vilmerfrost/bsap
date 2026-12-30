# bsap 2.8.0

Blood 0.0.28 with bcow 0.3.0, bsafe 0.4.0 and btelemetry 0.4.0.

- F75 adds command execution, temporary checkouts, guarded branch deletion and repository diagnostics.
- P21 adds reusable checkout snapshots and isolated build cache and venv copies.
- V04 adds compact bsafe handles with `--handle`.

Run the [release checks](AGENTS.md#before-you-commit) on macOS arm64 and Linux x86_64.
The suite has 41 unit tests and 28 torture checks. Check 28 reports elapsed times for a cold
miss, a warm hit and seeding. The goals are under one second cold and under 100 ms warm.
Measurements depend on Git, filesystem, workload and host load. Linux native checks need
a quiet reflink volume and writable /dev/shm. See the [usage guide](README.md#temporary-worktrees).
