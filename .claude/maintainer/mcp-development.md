# Working on hyperdb-mcp

Practical rules for changing the `hyperdb-mcp` crate: the tool surface, the byte and token budgets that tests enforce, behaviours that surprise LLM clients, daemon and recovery-test specifics, and npm packaging. Written 2026-11-30. Internals of the daemon are in `hyperdb-mcp/DEVELOPMENT.md`; manual checks are in `hyperdb-mcp/SMOKE_TESTS.md`; the roadmap is `hyperdb-mcp/ROADMAP.md`.

## Tool surface and README rules

Conclusion: any tool or parameter change must also update `hyperdb-mcp/src/readme.rs`. See [AGENTS.md, Modifying the HyperDB MCP Tool Surface](../../AGENTS.md#modifying-the-hyperdb-mcp-tool-surface).

- `hyperdb-mcp/tests/readme_tests.rs` checks structure only (`readme_mentions_every_tool`). Parameter rules and examples are human-maintained and go stale silently.
- The server currently exposes 33 tools. `generated_catalog_preserves_full_33_tool_contract` in `hyperdb-mcp/tests/tool_schema_tests.rs` pins the full list; adding or removing a tool means updating `LEGACY_TOOL_NAMES` there.
- `routed_tool_allowlist_matches_generated_schemas` and `generated_guidance_matches_database_side_effect_contract` check that tools which take `database` or `persist` document their side effects in the generated schema text.

## Budgets enforced by tests

| Budget | Limit | Where |
|---|---|---|
| `get_readme` text | under 24,000 bytes (and over 500) | `readme_is_non_trivial` in `hyperdb-mcp/tests/readme_tests.rs` |
| Generated tool catalog | `CATALOG_BYTE_BUDGET` = 57,344 bytes | `hyperdb-mcp/tests/tool_schema_tests.rs` |

- Symptom: the budget test fails after you add prose to a description. Cause: descriptions are part of every client's context on every session. Fix: shorten the description and move detail into the README (which has its own, smaller budget), not the other way round.
- `generated_catalog_budget_and_metadata_contract` checks the catalog budget and required metadata; read it before trimming. A per-parameter token constraint existed in earlier work; re-check the test file for its current form.
- `generated_catalog_readme_coverage_contract` fails when a tool name in the catalog is not in the README as a backticked name.

## Behaviours that surprise agents

- Database routing: the ephemeral primary database is the default; the `persistent` database is attached alongside it. `database` and `persist` select where a tool reads or writes. Aliases are lowercased, so `Sales` and `sales` are the same alias.
- Each database has its own `_table_catalog` for table metadata (`set_table_metadata`), so metadata follows the data when a database is attached elsewhere.
- Internal tables use `HYPERDB_INTERNAL_PREFIX`; `describe` hides `_tmp_*` scratch tables, and a scratch table must never leak into user-visible listings (PR #332 fixed one such leak).
- `execute` takes an array of statements and runs them atomically. Multi-statement strings and `SAVEPOINT` are rejected; DDL auto-commits in Hyper, so a batch mixing DML then DDL can fail with `0A000`.
- `query_file` defaults the table name to `data`; `kind` is optional.
- `replace_identifier` does not understand string literals; an identifier-looking token inside a literal can be rewritten. Known limitation.
- NUMERIC values too large for an f64 come back as JSON strings so no precision is lost; smaller ones are JSON numbers. Clients should parse such fields as decimal strings.
- `to_char` has no numeric overload; use `expr::TEXT` for numeric formatting.
- A Parquet file with a NullType column is rejected as a whole (42804). The README and tool help describe the workaround; keep that text accurate.
- `kv_set` `value_path` files are capped at 64 MiB.
- Every successful database-routed response carries `resolved_database` so an agent can see which database a call used; keep it correct when you add routing. `hyperdb-mcp doctor` (CLI subcommand, `--json` available) reports installation and launcher identity.

## Daemon and recovery tests

- Single-instance `daemon.lock`; health over a Unix domain socket or named pipe (no TCP port); state under `HYPERDB_STATE_DIR` (`daemon.json`). Idle shutdown is set with `HYPERDB_DAEMON_IDLE_TIMEOUT`.
- `hyperdb-mcp/src/daemon/legacy.rs` retires daemons from older releases; do not delete it until those releases are out of support.
- `hyperdb-mcp/tests/recovery_tests.rs` re-execs the MCP as a child with a relocated working directory and `HOME`. Symptom: `Hyper PID was not reported`. Cause: `HYPERD_PATH` unset, so the child cannot walk up to `.hyperd/current`. Fix: export an absolute `HYPERD_PATH`; see [AGENTS.md, Environment Setup](../../AGENTS.md#environment-setup).
- The hyperd identity guard in that file (`hyperd_identity_guard_accepts_a_live_engine`) reads `/proc/<pid>/exe` on Linux and `ps -o comm=` on macOS. An older version compared the process name and broke when Linux renamed the process after startup; that flake is fixed (historical).
- A CI flake on the release commit can fail the publish workflows' `verify` gate immediately. Recovery steps are in [release-runbook.md](release-runbook.md#recovery-ci-flake-on-the-release-commit).

## npm packaging

- The npm package is a thin launcher (`hyperdb-mcp/npm/bin.js`) plus one optional package per platform: `darwin-arm64`, `darwin-x64`, `linux-x64-gnu`, `win32-x64-msvc`. `bin.js` sets `HYPERDB_MCP_LAUNCHER_INFO` for the binary. `hyperdb-mcp/npm/bin.test.js` covers the launcher.
- The npm workflow (`.github/workflows/npm-build-publish.yml`) hard-codes the hyperd version it bundles. A hyperd bump must update both `hyperdb-bootstrap/hyperd-version.toml` and that workflow; `verify-hyperd-pin` guards the pin and `.github/scripts/verify-npm-hyperd-pin.py` guards the npm copy.
- Symptom: a smoke test passes but users get an old engine. Cause: the smoke test checked only the MCP binary version. Fix: also run the bundled `hyperd --version` from the installed tarball.
- Symptom: an `npx` MCP stays on an old version. Cause: usually a shadowing local or global install, not the registry. Fix: remove it, clear the npx cache, reconnect.
- Leave the npm sub-package changelogs under `hyperdb-mcp/npm/*/` alone; they have no `[Unreleased]` section (AGENTS.md reminder 8).

## Known follow-ups and limitations

- `replace_identifier` string-literal handling (above).
- Type-name casing in tool output is deliberately unchanged.
- `hyperdb-mcp/scripts/scrape_dc_sql_reference.py` regenerates `hyperdb-mcp/scripts/dc_sql_reference.md`, the SQL dialect reference behind the server instructions. Re-run it when the dialect text needs refreshing.
- The daemon extraction work (PR #385) will move daemon code out of this crate; check that PR before large daemon changes.
