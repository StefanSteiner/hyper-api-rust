# The `hyperd` engine: pin, benchmarks, stress baseline, quirks

Everything about the pinned `hyperd` binary that the repo docs do not already say: what else must change when the pin is bumped, when to record benchmarks, how the stress-test baseline is defined, observable engine quirks, and the history of the macOS-14 hang. Read it when bumping the pin, benchmarking, or debugging engine behaviour.

## Bumping the pin

The full procedure is the [`update-hyperd-release`](../skills/update-hyperd-release/SKILL.md) skill (read digests off the PyPI JSON API, edit `hyperd-version.toml`, verify, run the suite, A/B benchmark, log, PR). Use `fix(bootstrap):` for the commit so release-please cuts a patch; never hand-edit a crate version. Additions the skill does not spell out:

- **Use the pinned binary only.** `.hyperd/current` via `make download-hyperd`; confirm with `.hyperd/current/hyperd --version` (it must print the toml `version`; `__UNVERSIONED_HYPER__` means a foreign build). See [AGENTS.md](../../AGENTS.md).
- **Benchmark at 100M rows, median of at least 3 runs.** A -20% insert delta at 10M rows shrank to -5 to -7% at 100M; small runs are noise.
- **Distrust parallel (`x4`) numbers on a laptop.** Thermal throttling makes throughput fall monotonically across sequential runs. Report single-connection deltas only.
- **Bundle choice:** digests come from the PyPI wheels (see skill); the old advice about a Java-vs-C++ bundle applies only to the pre-wheel procedure.

### The npm pin and its drift guard

`.github/workflows/npm-build-publish.yml` keeps its **own copy** of the pin (`HYPERD_VERSION`, plus a `hyperd-wheel-tag` / `hyperd-sha256` per platform); it does not read `hyperd-version.toml`.

- **History:** PR #237 bumped the toml to 0.0.26359 but not the workflow, so npm `hyperdb-mcp@0.7.1` bundled the old 0.0.25080 engine and the macOS fix never reached npm users. v0.7.2 (#239) fixed the values and added `.github/scripts/verify-npm-hyperd-pin.py`, wired into `verify-hyperd-pin.yml`, which fails CI whenever the workflow pin differs from the toml (platform slug is the join key).
- **Rule:** a bump edits both files to identical values. The guard enforces it; the skill's step 4 shows the keys. Verify the shipped result with the bundled-`hyperd --version` check in [release-runbook.md](release-runbook.md#post-release-smoke-test-npm).
- `verify-hyperd-pin.yml` on its own only HEADs the toml's URLs; the npm comparison is the separate script.

## Benchmark-row policy

[`docs/hyperd-release-benchmarks.md`](../../docs/hyperd-release-benchmarks.md) takes a row on a pin bump **or** a material API change at an unchanged engine (edition/MSRV migration, hot-path rewrite, codegen-affecting dependency bump). Reason: each row is the baseline for the next A/B; if the API changes without a row, the next engine bump reports the sum of both changes as an engine delta. Track by version pair there; per-platform figures stay in [BENCHMARK_GUIDE.md](../../docs/BENCHMARK_GUIDE.md).

Reference data point: 0.0.25080 -> 0.0.26225 gave full-scan query +66% sync / +34% async, single-thread insert -5 to -7%. 0.0.26359 vs 0.0.25080 (same-session 100M-row A/B): full_scan +67% sync / +33% async, filtered about flat, bulk insert a soft -4 to -11% (cold-start variance, new engine ran second).

## Stress-run baseline profile

The long-running simulation is `stress_test_tcp_hyperbinary` (also `_arrow`, `_grpc`, `_replay`) in `hyperdb-api/tests/stress_test_main.rs`, configured entirely by `STRESS_*` environment variables read in `hyperdb-api/tests/stress_test/config.rs` (see also the README next to it). Chosen 2026-08-08 as the **canonical baseline** to re-run on every hyperd or API update so results stay comparable, the "memory-push" profile:

```bash
STRESS_DURATION=2700 STRESS_SEED=20260808 \
STRESS_THINK_MIN_MS=0 STRESS_THINK_MAX_MS=1 \
STRESS_DATABASES=6 STRESS_INSERTER_USERS=10 STRESS_QUERY_USERS=8 STRESS_MIXED_USERS=6 \
STRESS_BATCH_MIN=20000 STRESS_BATCH_MAX=100000 STRESS_QUERY_COMPLEXITY_MAX=8 \
STRESS_MAX_MEMORY_MB=49152 STRESS_MEMORY_LIMIT=56g \
STRESS_MAX_DISK_MB=40960 STRESS_MAX_CPU_PERCENT=100 \
HYPERD_PATH="$PWD/.hyperd/current" \
  cargo test -p hyperdb-api --release --test stress_test stress_test_tcp_hyperbinary -- --ignored --nocapture
```

- Needs roughly 40 GB free disk and 40 GB RAM headroom (peak about 40 GB RSS, about 26 GB disk).
- Why this profile: memory pressure catches leaks, OOM and allocator regressions, the failure modes worth tracking across engine bumps. A 1-hour "hot" CPU profile (fewer, faster users) is a secondary reference only.
- Reference results (hyperd 0.0.26225, macOS 26 arm64, both clean, 0 crashes): hot soak 3.72M ops, 4.4 GB RSS, p99 161 ms; memory-push 643k ops, 279M rows, 39.9 GB RSS, p99 2145 ms. Treat them as order-of-magnitude anchors, not pass criteria.
- Known harness bug: `summary.json` records `peak_cpu_percent` as 0.0 (the resource monitor does not capture CPU; real CPU was about 1000%). Does not affect validity.
- `--release` and the exact flag order above were not re-run while writing this note; confirm against the stress README.

## Observable engine behaviour

Facts learned by running against the binary (verify against the pinned version before relying on them):

- **Transactions:** after any SQL error the whole transaction is aborted (25P02) until `ROLLBACK`; nested `BEGIN` and `ROLLBACK` outside a transaction are warnings, not errors; DDL after DML in one transaction is error 0A000; after error plus rollback the first `fetch_scalar` may return NULL (protocol quirk), so confirm connection health with `execute_command`.
- **Catalog:** `information_schema.tables` does not exist (42P01); the database alias is the file stem (`mydb` for `mydb.hyper`).
- **`ROUND(expr::numeric, N)` returns integers:** a bare `::numeric` cast has scale 0, so the value is rounded to an integer before `ROUND` runs (6.27 and 5.66 both give `6.00`). This is the documented cast behaviour, not an engine bug. Cast to `NUMERIC(p,s)` explicitly or round the `double precision` value.
- **MCP daemon takeover blip:** when a newer `hyperdb-mcp` finds an older resident daemon (via `daemon.json`) it stops it and respawns its own version; if publishing the discovery file exceeds the spawn timeout the session falls back to a private local `hyperd` ("daemon unavailable, falling back to local mode"). The new daemon is alive afterwards, so the next `/mcp` reconnect attaches in daemon mode. One local-mode blip right after upgrading is expected; confirm with the `status` tool's `engine.mode`.
- **Transport default:** `HyperProcess::start_server` uses TCP unless `Parameters::set_transport_mode` says otherwise, and the test helper never sets one, so the suite exercises TCP. (Re-check the `TransportMode` doc comments if you rely on IPC being the default.)

## macOS-14 arm64 hang (history)

- **Affected:** `hyperd` **0.0.26225** on Apple Silicon running macOS earlier than 26 (the CI `macos-14` runner). The first `CREATE TABLE` on a connection hung forever: deterministic, the process never died or answered. Linux, Windows and macOS 26 were fine. 0.0.25080 was fine. It is an engine bug that no client or transport change could fix.
- **Held:** the 0.0.26225 bump (PR #219) was kept as a draft because of it, despite a real full-scan win. A temporary CI hang watchdog (sampling the wedged processes, uploading diagnostics, killing them so a bad build failed in about 5 minutes instead of 45) was kept until a good build was seen; it has since been removed.
- **Fixed:** in **0.0.26359**, whose release notes read "Fixed an issue in Hyper on Apple Silicon Macs running macOS versions prior to version 26". Pinned in PR #237 (PR #219 closed as superseded); the `macos-14` job then passed in about 6.5 minutes with the watchdog silent.
- **Operational lessons:** (1) when a candidate engine hangs a CI job, add a watchdog that fails fast with diagnostics instead of waiting for the job cap; (2) never commit a large binary to an upstream PR branch (GitHub keeps orphaned objects reachable through `refs/pull/*/head` forever); (3) the npm distribution follows its own pin (see above), which is how the fix initially missed npm users.
