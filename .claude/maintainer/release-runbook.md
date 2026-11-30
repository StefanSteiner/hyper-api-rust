# Release runbook (as practised)

How releases of hyper-api-rust actually go, what to check before cutting one, and how to recover when a step fails. Read this before every release. The canonical step-by-step commands live in [docs/GITHUB_OPERATIONS.md](../../docs/GITHUB_OPERATIONS.md#cutting-a-release) and the contributor/maintainer split in [CONTRIBUTING.md](../../CONTRIBUTING.md#release-process); this file adds the operational lessons and does not repeat those procedures.

## The flow in one paragraph

Conventional commits land on `main` -> `release-please.yml` opens or updates a `chore(main): release X.Y.Z` PR -> a maintainer merges it -> a maintainer creates the tag **and** GitHub Release by hand (`gh release create vX.Y.Z --target <merge-sha> --generate-notes`;
`skip-github-release: true` means merging the release PR creates no tag) -> the `release: published` event is the **sole trigger** for both publish workflows: `release.yml` (crates.io) and `npm-build-publish.yml` (npm). Never hand-edit crate versions or the root `CHANGELOG.md`.

## Pre-release checklist

Run through all of these before `gh release create`; each has bitten a past release.

1. **Both publish tokens are alive.** `CARGO_REGISTRY_TOKEN` (crates.io, used by `release.yml`) and `NPM_TOKEN` (npm, used by `npm-build-publish.yml`) can expire silently between releases. Both were dead at the same time for v0.7.1. See "Expired tokens" below for the misleading error signatures. If in doubt, rotate first.
2. **No prior release PR is stuck on `autorelease: pending`.**
   - Symptom: release-please runs green but opens no release PR; the log says `There are untagged, merged release PRs outstanding - aborting`.
   - Cause: a previous release PR still carries `autorelease: pending` (typically after a manual release).
   - Fix: `gh pr list --repo tableau/hyper-api-rust --label "autorelease: pending" --state merged`, then flip each to tagged: `gh pr edit <n> --repo tableau/hyper-api-rust --remove-label "autorelease: pending" --add-label "autorelease: tagged"`. Needs the personal GitHub account (see [dev-environment.md](dev-environment.md#github-accounts)).
3. **Flip the *new* release PR's label before `gh release create`.** The release creation fires `release: published`, which re-runs release-please to re-anchor the next `-rc.N` (#308); that re-run aborts if a merged release PR is still `pending`. After a manual release the label is not flipped automatically, so do it as part of the runbook (the runbook order in GITHUB_OPERATIONS already does this).
4. **Release-commit CI is green on `main`** (see "CI flake on the release commit" - the publish `verify` gate reads it).
5. **Version is what you expect.** Read the release PR title. While on the `-rc.N` line the counter advances from any conventional commit. Before 1.0 the repo used `bump-minor-pre-major: true`, so `feat:` gave a minor bump and even breaking changes never gave a major. A non-default version needs an empty commit on `main` with a `Release-As: X.Y.Z` footer (see GITHUB_OPERATIONS, "`Release-As:` is an override").
6. **A hyperd bump touches two files.** If the release includes a `hyperd` pin bump, confirm npm bundles the same engine (see [hyperd-engine.md](hyperd-engine.md#the-npm-pin-and-its-drift-guard)).
7. **Required status checks.** `version-forward` (the *job* name in `verify-release-pr-version.yml`, not the workflow file name) is a required check on `main`. After adding any new required check, rebase or update every already-open PR (`@dependabot rebase` for Dependabot PRs); a required check with no check-run on the head SHA shows "Expected - waiting for status" forever.

## Lockstep pins, Cargo.lock and publish order

These came out of the v0.4.0 release, which needed five sequential fixes because `hyperdb-compile-check` is its own workspace. Pre-check them whenever a new crate is added or release plumbing is touched.

- **Every internal exact pin (`version = "=X.Y.Z"` on a sibling crate) must sit between `# x-release-please-start-version` and `# x-release-please-end` markers**, and the file must be listed in `extra-files` of `release-please-config.json`. Both are required.
  One unwrapped pin breaks the whole release PR with a dependency-resolution error (`failed to select a version for the requirement ... = "=0.3.1"`) in every build/test/clippy job at once. Refreshing `Cargo.lock` does not help; it fails before the lock matters.
- **`Cargo.lock` sync is automatic now.** `release-please.yml` has a step that syncs the lock and pushes a commit onto the release branch (the manual lock-sync commit of v0.3.x/v0.4.0 is gone). Its "Verify lockfile diff is workspace-only" guard builds its allow-list from `cargo metadata` for the root workspace *and* `hyperdb-compile-check/Cargo.toml`.
- **`release.yml` aborts before publishing if the tag does not match** the `hyperdb-api-core` and `hyperdb-compile-check` versions. That is a safety net: if it fires, nothing reached crates.io. Merge the bump, then recreate the tag on the release commit.
- **Publish order** (derived only from version-pinned edges; path-only deps impose no ordering): `hyperdb-api-salesforce` -> `hyperdb-api-core` -> `hyperdb-api` -> `hyperdb-compile-check` -> `hyperdb-api-derive` -> `hyperdb-mcp` -> `hyperdb-bootstrap` -> `sea-query-hyperdb`. `cargo publish` resolves every version-pinned sibling dep, optional ones included, against the live crates.io index while packaging.
- **`hyperdb-api` and `hyperdb-api-derive` dev-depend on each other. Keep both dev-dep entries path-only (no `version`)**; versioned entries make the publish graph a cycle.
- **`hyperdb-compile-check` is published with `--allow-dirty`** because it has its own committed `Cargo.lock`, which cargo re-resolves against the live index right after `hyperdb-api` goes out. Root-workspace crates do not need the flag.
- **Lesson:** anything that enumerates "workspace crates" (version markers, lock guard, publish order, publish flags) must also account for `hyperdb-compile-check` living outside the root workspace. Grep for `cargo metadata` and member lists when touching release plumbing.
- **`workflow_dispatch` re-runs check out at the tag, not `main`.** A workflow fix on `main` does nothing until the tag is moved onto it (`git tag -f vX.Y.Z <sha> && git push -f origin vX.Y.Z`), and a tag move does not re-fire `release: published`, so trigger npm yourself: `gh workflow run npm-build-publish.yml --field tag=vX.Y.Z`.

## Manual release steps (summary)

The exact commands are in [GITHUB_OPERATIONS.md](../../docs/GITHUB_OPERATIONS.md#manual-tag-step-after-release-please-pr-merge). In order: fetch and confirm `main` is at the release-PR merge SHA; confirm the manifest version; flip the release PR to `autorelease: tagged`; `gh release create vX.Y.Z --target <merge-sha> --generate-notes`; watch both publish workflows; verify the artifacts (below). `release.yml`'s own "Create GitHub release" step does not conflict with the manually created release.

Poll long-running jobs with short sleeps (about 90 s or less per call when the polled command is itself a network call); a foreground command that exceeds the tool timeout is killed and reads as a false hang.

## Recovery: CI flake on the release commit

- **Symptom:** `release.yml` and `npm-build-publish.yml` both fail immediately with `publish` skipped.
- **Cause:** each has a `verify` job that polls `check-runs` for the tagged SHA and exits 1 the instant any check-run is `completed` and non-success. It does not wait for a rerun. One flaky test on the release-commit CI therefore fails both publishes.
- **Fix (when the flake is confirmed benign):**
  1. `gh run rerun <release-commit-CI-run-id> --failed`, and wait until the whole CI run is `completed success`.
  2. Then `gh run rerun <crates-release-run-id>` and `gh run rerun <npm-run-id>` (full reruns, so `verify` re-polls green and publish proceeds).
- Expect 20-40 minutes of serialization: Windows CI on `main` queues behind the previous push's CI.
- Example: v0.7.3's release commit flaked on Ubuntu in `hyperdb-mcp/tests/recovery_tests.rs` (a cleanup guard compared the process name to `hyperd` while Linux `hyperd` renames its main thread to `hyperdMain`). The test guard now has handling for the rename (historical; check the file if a similar flake reappears).

## Recovery: expired tokens

- **crates.io (`release.yml`):** fails on the *first* crate in publish order with `status 403 Forbidden: authentication failed`.
- **npm (`npm-build-publish.yml`):** fails with `npm error code E404` / `404 Not Found - PUT https://registry.npmjs.org/<pkg>` / `'<pkg>@X' is not in this registry`. **This is expired auth, not a missing package**: npm answers 404 rather than 403 on a PUT with an invalid token. Auth is `NODE_AUTH_TOKEN` from the `NPM_TOKEN` secret (not OIDC).
- **Recovery loop:**
  1. Check what already published; publishes are immutable, so a rerun is only clean if nothing landed. Both failures hit package #1, so nothing had.
  2. The maintainer rotates the secret (`gh secret set CARGO_REGISTRY_TOKEN --repo tableau/hyper-api-rust` / `gh secret set NPM_TOKEN --repo tableau/hyper-api-rust`). Agents must not handle raw token values.
  3. `gh run rerun <run-id> --failed` reruns only the publish job (cached-green `verify` and `build-npm` jobs are reused; secrets are read at job time).
  4. Re-verify every artifact at the new version.
- **Verifying crates.io:** `curl https://crates.io/api/v1/crates/<crate>` **requires a `User-Agent` header**; without one the API returns non-JSON and every crate looks "not published". Use `curl -A "release-check (github.com/tableau/hyper-api-rust)" ... | jq -r .crate.max_version`. `npm view <pkg> version` needs no such header.
- `RELEASE_PLEASE_TOKEN` (the PAT that lets release-please PRs trigger CI) also expires; rotation steps are in GITHUB_OPERATIONS.

## Post-release smoke test (npm)

Check the artifact you just published, not whatever MCP happens to be connected.

1. **Gate on the self-reported version first.** A long-lived MCP server reflects what was pinned or cached when the session started; a smoke test through it can pass against the previous release (a false green). Likewise `npx -y <pkg>` can be shadowed by a local or global install (see [dev-environment.md](dev-environment.md#npm-quarantine-and-npx-shadowing)).
2. **Check the bundled engine, not just the MCP version.** npm 0.7.1 shipped a stale `hyperd` and the check that would have caught it (`hyperd --version` from the tarball) was missing. Method that sidesteps any local install policy:

   ```bash
   npm view hyperdb-mcp-darwin-arm64@X.Y.Z dist.tarball      # prints the tarball URL
   mkdir -p /tmp/npm-verify && cd /tmp/npm-verify
   curl -sLO <tarball-url> && tar -xzf *.tgz
   find . -name hyperd -type f -exec {} --version \;           # must equal the pin in hyperd-version.toml
   ```

   Do the same for `hyperdb-api-node-<platform>`. The result must equal the `version` in `hyperdb-bootstrap/hyperd-version.toml` (reported as `main.0.0.<build>.r<hash>`).
3. **Run a clean-room MCP handshake** against the fresh artifact: spawn `npx -y hyperdb-mcp@X.Y.Z` over stdio, do the JSON-RPC handshake, list tools and assert the new surface.
   When a live session MCP shares the machine, use `--ephemeral-only` (otherwise the shared persistent database fails with `55006 file is locked`) and `--no-daemon` (otherwise the fresh client takes over the shared resident daemon). Confirm both flags with `hyperdb-mcp --help` before use. The in-repo driver for the whole flow is [`.claude/workflows/plan-to-release.js`](../workflows/plan-to-release.js).
4. **Verify crates.io** for all eight crates (header note above).

## Release history

| Version | Date | What shipped | Lesson |
|---|---|---|---|
| 0.4.0 | 2026-06-02 | Compile-time SQL validator (`query_as!`, `derive(Table)`, `hyperdb-compile-check`) | A new separate-workspace crate needs special handling in markers, lock guard, publish order and `--allow-dirty`; took five fixes (#97, #98, #100-#102). |
| 0.5.0 | 2026-06-07 | Daemon discovery hardening | Zero plumbing fixes once the above were done. Flip the release PR label after a manual release. |
| 0.7.0 | 2026-07-11 | KV-store MCP surface (#193), breaking `SetOutcome` reshape | Clean release; the clean-room smoke test caught a stale pinned MCP before it gave a false green. |
| 0.7.1 | 2026-08-25 | `hyperd` 0.0.26359 (#237) | Both publish tokens expired; npm bundled the old engine because its workflow hardcodes the pin. |
| 0.7.2 | 2026-08-26 | npm engine fix (#239) + drift guard | Always run the bundled `hyperd --version` post-release. |
| 0.7.3 | 2026-08-28 | MCP diagnostics/daemon resilience fixes (#243), Windows test fixes | A CI flake on the release commit fast-fails both publish `verify` gates; rerun CI then both publishes. |
| 1.0.0-rc.1 to rc.6 | 2026-09-05 to 2026-11-23 | 1.0 release-candidate series | #308: a stale `Release-As:` footer made release-please propose an already-published rc; fixed by #315 (`release: published` re-anchor, `version-forward` guard, label-before-release runbook). |

The authoritative history is the root [CHANGELOG.md](../../CHANGELOG.md); this table keeps only the lessons.

## Known repo-config gaps

- `ci.yml` has `paths-ignore` for Markdown/docs, but branch protection requires the matrix jobs, so a docs-only PR cannot satisfy them and merges only via admin bypass. The standard fix is an always-run "CI gate" job that branch protection requires instead of the individual jobs.
- Planned: migrate `main` protection to a GitHub ruleset after 1.0.0 ships (documented in GITHUB_OPERATIONS).
- Compile-time-validator wiki page (what it is, how to enable `features = ["compile-time"]`, the `derive(Table)` + `query_as!` pattern, module-ordering constraint, VS Code `HYPERD_PATH` setup, `rust-analyzer.procMacro.ignored` escape hatch) was a planned release follow-up; draft material is in `hyperdb-api-derive/README.md`. Unverified whether it was written.
