# In-flight work (snapshot 2026-11-30)

What is open, what comes next, and where it lives, so work can resume on a
fresh machine. This is a snapshot: check `gh pr list -R tableau/hyper-api-rust
--author StefanSteiner` before trusting it, and update or delete entries as
they land.

## Open upstream PRs

All branches are on the fork `StefanSteiner/hyper-api-rust`; PRs target
`tableau/hyper-api-rust` `main` with `--head StefanSteiner:<branch>`.

| PR | Branch | What | State on 2026-11-30 |
| --- | --- | --- | --- |
| #385 | `docs/hyperdb-daemon-extraction` | Design spec and plan for extracting the MCP daemon into `hyperdb-daemon` (phases 0, S, A, B) | Awaiting review |
| #386 | `docs/bench-hyperd-startup-cost` | Phase 0: `hyperd_startup_cost` example and BENCHMARK_GUIDE section | CI green, awaiting review |
| #387 | `fix/daemon-control-token` | Phase S.1: per-daemon control token on `STOP` / `REPORT_HYPERD_ERROR`, `protocol_version` in `daemon.json` and `STATUS` | CI green, awaiting review |
| #384 | `feat/linux-arm64-ci` | `linux-arm64` platform in `hyperdb-bootstrap`, advisory Linux ARM CI legs | One SAST check red; investigate before merge |
| #377 | `release-please--branches--main` | release-please PR | Stale; release-please regenerates it on the next push to `main` |

## hyperdb-daemon extraction (#385)

The spec and plan are in `docs/superpowers/specs/2026-11-24-hyperdb-daemon-extraction-design.md`
and `docs/superpowers/plans/2026-11-24-hyperdb-daemon-extraction.md` on the
branch of PR #385. Decisions already made by the maintainer, so they are not
re-opened:

- **Why share an engine:** a `.hyper` file is locked by the `hyperd` that
  opened it, so processes that need the same databases need one engine.
  Startup cost is secondary (Phase 0: about 61 ms spawn to first query, about
  56 MiB idle RSS, SCRAM adds about 0.5 ms per connect).
- **One engine per app ID.** Each application (for example the MCP, an index
  service, a catalog service) has its own engine; its processes share it, apps
  do not share databases and update independently. `--app <id>`, IDs
  `[a-z0-9-]`; the MCP is app `mcp` and keeps `~/.hyperdb`; others use
  `~/.hyperdb/apps/<id>/`. The separation is organisational, not a security
  boundary (same OS user).
- **Transport:** TCP loopback with a per-daemon generated password; `hyperd`
  gets only the SCRAM verifier through `--config` (`authorized_users`) plus
  mandatory `--strict-settings-mode` and a startup self-check. No gRPC, no IPC
  for new shared engines. Remote engines are future work only.
- **Launcher:** a standalone `hyperdb-daemon` binary (option L2) with a
  language-neutral contract (`acquire --app <id> --json`,
  `exec --app <id> -- <cmd>`, documented `daemon.json` and control protocol)
  so Hyper API users in other languages can use it; a Rust `acquire()` sits
  on top. The crate itself can stay internal.

### Next steps

1. Land #386 and #387.
2. **PR 2 = S.3 + S.4 + S.2** in one PR:
   - S.3: strict-SCRAM client mode in `hyperdb-api-core` / `hyperdb-api`.
   - S.4: daemon-generated engine password over `--config` +
     `--strict-settings-mode`, the startup self-check, and `engine_user` next
     to the password in `daemon.json`. The plan has the verifier format; the
     SCRAM primitives already exist in `hyperdb-api-core/src/client/auth.rs`.
   - S.2: docs.
   - Budget agreed for it: two Sonnet engineers, one deep review, Windows
     clippy once (see [working-rules.md](working-rules.md)).
3. Phase A (crate move) any time; Phase B needs a go decision and issue #242
   fixed first.

## Other follow-ups

- **Pre-1.0 audit.** Done; its fixes merged as PR #354 ("Pre 1.0 audit",
  2026-10-11). Report any security concern through
  [SECURITY.md](../../SECURITY.md).

- **npm Linux ARM packages** after #384 lands (the npm publish workflow
  hardcodes its platform list and `hyperd` pin; see
  [hyperd-engine.md](hyperd-engine.md)).
- **1.0.0 cut.** The workspace is on the `1.0.0-rc.N` line. When the final
  ships, remove the prerelease keys from `release-please-config.json` (see
  [docs/GITHUB_OPERATIONS.md → Pre-releases](../../docs/GITHUB_OPERATIONS.md#pre-releases))
  and roll over the per-crate changelogs.
