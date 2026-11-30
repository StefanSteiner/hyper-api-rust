# Debugging and testing

Test-suite facts that are not in AGENTS.md, known flakes with their causes and fixes, how to diagnose hyperd-backed failures, numeric bug patterns, and Hyper SQL behaviours that have bitten tests. Written 2026-11-30. For commands and `HYPERD_PATH` setup, see [AGENTS.md](../../AGENTS.md#build-and-test-commands).

## Suite structure

- Integration tests live in `hyperdb-api/tests/` (high level), `hyperdb-api-core/tests/` (client level) and `hyperdb-mcp/tests/` (35 files at the time of writing, including `recovery_tests.rs`, `readme_tests.rs`, `tool_schema_tests.rs`, `attach_tests.rs`). Protocol and type unit tests are inline in `hyperdb-api-core/src/`.
- Nearly every test starts a real `hyperd` through `HyperProcess::new()`; `Drop` stops it. A misconfigured engine therefore hangs rather than erroring.
- Run one crate with `cargo test -p <crate>`, one file with `--test <stem>`. `make test` sets `HYPERD_PATH` for you.
- Rustdoc is a separate CI gate: run `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps -p <crate>` before opening a PR. Private intra-doc links are the usual failure.
- Match CI exactly for the green claim: `cargo clippy --workspace --all-targets --all-features -- -D warnings` on the same toolchain CI uses. CI tracks `stable`, which moves; identical code has gone red on a newer toolchain.
- Windows-only breakage (ungated `cfg(unix)` helpers, `\\?\` paths, backslashes in JSON) is caught by Windows CI, not macOS. A local Windows-target `cargo clippy --target x86_64-pc-windows-msvc --keep-going` catches the first kind if the C toolchain bits for `ring` are stubbed.

## Known flakes and past flakes

- Symptom: `recovery_tests` watchdog or health cases fail with `Hyper PID was not reported`. Cause: `HYPERD_PATH` unset, so a child re-exec with a relocated cwd and `HOME` cannot find `.hyperd/current`. Fix: export an absolute `HYPERD_PATH`.
- Symptom (historical): an ubuntu CI leg failed `recovery_tests` on the hyperd identity guard. Cause: Linux renames the hyperd process after startup, so a name comparison failed. Fix, already landed: the guard resolves `/proc/<pid>/exe` on Linux and uses `ps -o comm=` on macOS (`hyperd_identity_guard_accepts_a_live_engine`).
- Symptom: a macOS arm64 CI test hangs inside hyperd. Cause: an older engine build deadlocked in JIT exception-frame registration. Fix: the pinned engine includes the fix; do not hold a bump for it. The old watchdog is gone; if a new pin hangs CI, add a temporary fast-fail watchdog with diagnostics (see [hyperd-engine.md](hyperd-engine.md)) and open an issue.
- Symptom: a test that matched an engine error message fails after a hyperd bump. Cause: wording changed (for example the query-timeout text, commit `7a2fd59` on PR #384). Fix: match on SQLSTATE where possible, otherwise update the expected text and note the engine version.
- A release-commit CI flake fast-fails the publish workflows' `verify` gate with no wait. Recovery: re-run the failed CI jobs, wait for green, then re-run both publish workflows. Details in [release-runbook.md](release-runbook.md#recovery-ci-flake-on-the-release-commit).

## Diagnosing a hyperd-backed failure

1. Confirm the engine: `.hyperd/current/hyperd --version` must match `hyperdb-bootstrap/hyperd-version.toml`.
2. Rerun the single failing test with `--nocapture` and an absolute `HYPERD_PATH`. Read the real output; if nothing prints for about 30 seconds, treat it as a hang, not a pass.
3. Look at the `hyperd*.log` left in the test's working directory (gitignored; never commit it). It shows the server-side error and SQLSTATE.
4. Check for a leftover `hyperd` process from a killed run (`ps aux | rg hyperd`) before assuming a port or file-lock problem.
5. Never invent `hyperd` flags. Use `hyperd --help` or an existing call site.
6. Compare against the pre-change tree (`git stash` or a worktree) before blaming the engine.

## Numeric and decimal bug patterns

- Narrowing `as` casts on integers silently truncate. The numeric sign bug and several Arrow decimal bugs came from them; use `TryFrom` (AGENTS.md reminder 7).
- Parameters: PostgreSQL binary is big-endian, each parameter has its own format code, and a scaled `Numeric` must be bound with an unspecified OID so the server infers the scale (PR #376).
- A bare `::numeric` truncates to scale 0; give the precision and scale explicitly.
- `ROUND(x::numeric, N)` yields integers because a bare `::numeric` has scale 0; tests that compare rounded numerics should cast to `NUMERIC(p,s)` explicitly.
- Always test: negative values, zero, scale 0, scale equal to precision, the i64 and i128 boundaries, and NULL.

## Hyper SQL behaviours that bit tests

- No `ON CONFLICT`, `MERGE`, `PRIMARY KEY` or `UNIQUE` (SQLSTATE `0A000`). Upsert with `UPDATE` then `INSERT ... WHERE NOT EXISTS`.
- DDL auto-commits inside a transaction; DDL after DML in the same transaction returns `0A000`.
- Multi-statement strings are rejected; send statements one at a time.
- `to_char` has no numeric overload (`42601`); use `::TEXT`.
- `information_schema` and `pg_catalog` do not exist; use the catalog API or the `describe` tool.
- A Parquet file with a physical NullType column makes the engine reject the whole file (`42804`); cast or drop the column in the writer.
- No SERIAL, UUID or JSON types.
- `NUMERIC` precision above 18 needs file format version 3.
