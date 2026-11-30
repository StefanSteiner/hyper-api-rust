# Design history

Why the major features of hyper-api-rust look the way they do. Each section gives the decisions, the reason behind each, and the lessons that still matter. Specs and plans live under `docs/superpowers/` and are linked rather than repeated. Written 2026-11-30; where a fact has since been superseded, only the latest version is kept.

## KV store (M1 API, M2 MCP, issue #192)

Conclusion: the KV store is one backing table per store with no primary key, and every "atomic" operation is built from plain UPDATE and INSERT statements.

- Hyper has no `ON CONFLICT`, `MERGE`, `PRIMARY KEY` or `UNIQUE` (SQLSTATE `0A000`, "Index support is disabled"). Upsert is therefore `UPDATE`, then `INSERT ... WHERE NOT EXISTS`, inside one transaction.
- `query_as!` could not be used inside the crate that defines the KV tables, so the KV code uses plain parameterised SQL.
- M2 promoted `kv_store_in` and `kv_list_stores_in` to public API so the MCP can address a named database.
- MCP stores are ephemeral by default; persistence is opt-in through the `database` argument.
- Issue #192 added a "created" signal on `kv_set`, `value_bytes`, an overwrite guard, `value_path` (file input, hard-capped at 64 MiB in `hyperdb-mcp/src/server.rs`), atomic `kv_set_many`, `kv_size` in bytes and `kv_list values:true`. It shipped in 0.7.0 with a breaking reshape of `SetOutcome`, `BatchSetOutcome` and `BatchGuardOutcome`, plus `set_if_absent`, `set_batch_if_absent`, `byte_size` and `entries`.
- Lesson: a clean-room smoke test of the real npm artifact (not a local build) is what catches packaging mistakes. See [mcp-development.md](mcp-development.md).

Specs and plans: `docs/superpowers/specs/2026-07-08-kv-store-design.md`, `docs/superpowers/specs/2026-07-10-kv-mcp-llm-ergonomics-design.md`, `docs/superpowers/plans/2026-07-08-kv-store-m1-api.md`, `docs/superpowers/plans/2026-07-09-kv-store-m2-mcp.md`, `docs/superpowers/plans/2026-07-11-kv-mcp-llm-ergonomics.md`.

## `stream_as` and Form 5 (issue #91)

- Streaming `FromRow` decoding was added so large results can be mapped to structs without materialising them, keeping the "results always stream" rule from [AGENTS.md](../../AGENTS.md).
- Shipped in 0.4.0. Mapping rules are in `docs/ROW_MAPPING.md`; the release notes are in `docs/WHATS_NEW_0.4.md`.
- Lesson: keep one decoding path for streaming and non-streaming; the second path was where bugs hid.

## Compile-time validator (`query_as!`, `derive(Table)`)

- Validation runs each statement as a `LIMIT 0` dry run against a shared embedded hyperd, so the compiler sees the real column types and the real error text.
- Tables are seeded lazily and driven by SQLSTATE: an "undefined table" error triggers registration of the type that `derive(Table)` recorded, then a retry. rust-analyzer can expand `query_as!` in a process where no derive ran, so validation skips instead of reporting a false "not registered" (see AGENTS.md, Editor Setup).
- It is behind the off-by-default `compile-time` feature of `hyperdb-api-derive`.
- `BoundParam` in `hyperdb-api/src/query_as.rs` captures the wire encoding at bind time. The earlier gap where unbound arguments were not checked is fixed.
- Release note: the release that introduced it changed behaviour for users of the derive crate; keep that in mind when reading old changelog entries.

## Savepoint removal

- Savepoints were removed from the public API because hyperd does not support them reliably, and DDL auto-commits inside a transaction anyway. See `docs/TRANSACTIONS.md`.
- The MCP rejects `SAVEPOINT` inside batches (`hyperdb-mcp/src/sql_classify.rs`) and the LLM-facing README has no BEGIN, COMMIT or SAVEPOINT elements.
- Lesson: the transaction story is "the engine owns it"; the MCP `execute` array is the atomic unit, not a user-visible transaction.

## Daemon discovery hardening (issue #114, PR #115)

- Goal: a stale or foreign process must never be mistaken for the daemon. The result was a single-instance `daemon.lock`, an identified health reply (`PONG_TOKEN` in `hyperdb-mcp/src/daemon/health.rs`), version takeover when a newer client meets an older daemon (`client_should_take_over` in `spawn.rs`), and a resident-by-default daemon with an idle timeout (`HYPERDB_DAEMON_IDLE_TIMEOUT`).
- The health channel is now a Unix domain socket or named pipe; `hyperdb-mcp/src/daemon/mod.rs` states there is no TCP port. Older notes about a port 7485 scan describe superseded behaviour (historical). `hyperdb-mcp/src/daemon/legacy.rs` retires old TCP daemons.
- The daemon connects to its engine over IPC (PR #304). State lives under `HYPERDB_STATE_DIR` and `daemon.json`.
- Internals are documented in `hyperdb-mcp/DEVELOPMENT.md` (Daemon Mode Internals); do not duplicate them here.

## MCP agent-UX work (PR #332)

Spec `docs/superpowers/specs/2026-08-13-hyperdb-mcp-agent-ux-design.md`, plan `docs/superpowers/plans/2026-08-13-hyperdb-mcp-agent-ux.md`.

- `query_file` defaults its table name to `data`; `kind` is optional; `describe` hides internal `_tmp_*` tables (`is_internal_table` and `HYPERDB_INTERNAL_PREFIX` in `hyperdb-mcp/src/engine.rs`).
- Tool descriptions were trimmed to meet the byte and token budgets in [mcp-development.md](mcp-development.md).
- `replace_identifier` in `server.rs` does not understand string literals. This is a known limitation, not a bug to fix in passing.
- Type-name casing in tool output was deliberately left alone; changing it would break clients that match on it.

## Atomic `execute`

- `ExecuteParams.sql` is a `Vec<String>`; the whole array runs in one engine transaction (an RAII `Transaction`), so any failure rolls back everything.
- Because DDL auto-commits in Hyper and multi-statement strings are rejected, batches are classified statement by statement in `sql_classify.rs` and rejected up front when they cannot be atomic.

## rmcp 3.x migration (PR #331)

- Moved the MCP server from rmcp 1.x to 3.4, which closed three advisories on the stdio-only server.
- Renames you will meet in old code: `Content` became `ContentBlock`, `RawResource` became a `Resource` builder, and `ServerInfo` and `ClientInfo` became `ServerConfig` and `ClientConfig`.
- Lesson: a backgrounded `cargo` run's exit code can lie; re-run in the foreground and read the output before trusting a green.

## Typed prepared parameters (PR #376)

- Each bound parameter carries its own format code (`ParamFormat`). PostgreSQL binary is big-endian, and the core `SqlParam` encoding was corrected to match.
- A scaled `Numeric` needs an unspecified OID so the server infers the scale; a fixed OID loses it.
- The Node binding's `prepareTyped` coerces values to the declared OID.

## Numeric and Arrow decimal bugs

- A numeric sign bug in `Numeric` encoding and the Arrow decimal paths was found through real data. The fix and the narrowing-cast rule (AGENTS.md reminder 7) came from it.
- Lesson: test negative values, scale 0, scale equal to precision, and values near the i64 and i128 boundaries for every numeric path. See [debugging-and-testing.md](debugging-and-testing.md).

## Error taxonomy

- `hyperdb-api/src/error.rs` separates `Internal` (our bug) from `InvalidOperation` (caller misuse), keeps SQLSTATE-bearing variants, and uses one constructor per variant. Prefer a constructor to building the variant by hand so the SQLSTATE is never dropped.

## hyperdb-daemon extraction (direction, PR #385)

- Public parts only: the extraction proceeds in phases 0, S, A and B, with one shared engine per application ID.
- The spec and plan are on the PR #385 branch, not on `main`; link by PR number.
- Engine auth uses a generated password in PostgreSQL's SCRAM-SHA-256 verifier format; there is no gRPC or IPC surface in the first cut.

## Process lessons

- Final-sweep reviewers find the seam bugs that per-iteration reviewers miss; run a deep review at the end of a plan.
- Verify a reviewer's claim first-hand before acting on it.
- Release-please rc-anchor regression (PR #315) and the planning-artifact convention are covered in [CONTRIBUTING.md](../../CONTRIBUTING.md) and `docs/GITHUB_OPERATIONS.md`.

## Other specs

`docs/superpowers/specs/2026-09-04-rust-188-edition-2024-design.md` and `docs/superpowers/plans/1_88_uplift/` (edition and MSRV uplift), `docs/superpowers/plans/2026-09-05-post-rc-cleanup.md`, `docs/superpowers/plans/2026-09-07-release-please-rc-anchor-308.md`, and the MCP security and PG-wire TLS specs and plans dated 2026-10-10.
