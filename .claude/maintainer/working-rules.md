# Working rules for contributors, human or agent

The maintainer's standing rules for anyone working in this repo, each with the reason it exists. They sit on top of [AGENTS.md](../../AGENTS.md) (build commands, conventions, numbered reminders), [CONTRIBUTING.md](../../CONTRIBUTING.md) and [docs/RUST_GUIDELINES.md](../../docs/RUST_GUIDELINES.md); where they overlap those win. Read this before your first PR.

## Gates before committing or opening a PR

CI runs these as separate jobs, so passing one proves nothing about the others. Run all four:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps -p <crate-you-touched>
npx markdownlint-cli2            # only if you touched Markdown
```

- **Clippy must be CI's exact command on CI's exact toolchain.** `rust-toolchain.toml` pins `channel = "stable"`, a moving target, and CI installs the newest stable. In July 2026 PR #182's clippy went red on code byte-identical to `main`: a local run of a narrower command (`-p hyperdb-api --example ...`) was the first miss, and the real cause was local stable 1.95 against CI's freshly released 1.97, which tightened `dead_code`, `useless_borrows_in_formatting` and `manual_assert_eq`.
  So: copy the command from `.github/workflows/ci.yml` verbatim; check `rustup check`/`rustc --version` against what CI will use and, if behind, run `cargo +<newer> clippy ...` and `cargo +<newer> fmt --all --check`.
- **A cached green is not a green.** `Finished ... in 0.27s` with no `Checking`/`Compiling` lines verified nothing. Touch a source file or `cargo clean -p <crate>` and confirm crates were actually checked.
- **CI halts at the first failing crate**, so its log shows only the first wave. A full local run shows every wave at once.
- **`cargo doc` is its own gate.** PR #332 failed only on the `doc` job: a public item's doc comment linked to a private item (`rustdoc::private_intra_doc_links`). Clippy and tests cannot see that. Demote such links to plain code spans; also watch broken or renamed intra-doc links and bare-URL warnings. The CI command is `make doc`.
- **Windows-only failures:** see [dev-environment.md](dev-environment.md#windows-target-clippy-on-macos) for the local reproduction.
- **Markdownlint** is not a CI gate, so nothing else catches it; the markdownlint reminder at the end of AGENTS.md lists the four traps (duplicate `### Fixed` siblings, bare fences, bulk fence fixers, nested config replacing the root).
- **Per-crate changelog:** user-visible changes to a publishable crate need a bullet under that crate's `## [Unreleased]` (the per-crate changelog reminder in AGENTS.md). Never hand-edit the root `CHANGELOG.md`.

## Evidence and honesty

- **Never claim a test, build or check passed without having seen its real output and exit code.** Tests start a real `hyperd`; a broken setup hangs instead of failing. If a command is silent for about 30 seconds, report it as hanging or failed. A green claim with no captured output is a defect. One detached agent once reported a green gate that an independent rerun falsified, which is the empirical case for separating doer and validator.
- **Background tasks lie about exit codes.** A backgrounded `cargo` run's "exit code 0" from the task wrapper can describe the wrapper, not the command. Redirect output to a log and write the real `$?` to a sentinel file, then read both.
- **Long runs need a detached run.** `cargo test --workspace --all-targets` outlasts a two-minute tool timeout and gets killed (exit 143), which looks like a hang. Run it as `( cargo test ... > /tmp/log 2>&1; echo EXIT=$? > /tmp/sentinel ) &` and poll the sentinel with short sleeps.
- **Don't invent flags, parameters or APIs.** Confirm against `--help`, an existing script, a Makefile target or the docs. A fabricated `hyperd` startup parameter once made hanging tests look green. Search the whole repo (`src/`, `tests/`, `docs/`, CI configs) before concluding something does not exist.
- **Verify a verifier.** A review or workflow stage that returns nothing and is read as "no findings" is worse than no review; assert the shape of a reviewer's verdict and fail loudly when it is empty.

## Code and docs conventions

- **Prefer code comments over separate docs.** Put implementation detail in rustdoc (`///`, `//!`) next to the code; reserve `DEVELOPMENT.md` for cross-cutting architecture, decisions and workflows that map to no single code location. Why: docs drift from code, and comments are updated when the code is.
- **Say the caveat instead of overclaiming.** "No check-then-write race" without "within one process" was found wrong in review; qualify documented guarantees.
- **Keep changelog, rustdoc and tests telling one story.** Cross-file contradictions (a changelog saying one thing, the code and its test another) only show on the integrated branch; check them in the final sweep.
- **Narrowing integer `as` casts are banned** (the narrowing-cast reminder in AGENTS.md). Use `TryFrom`.
- **Update the MCP README** (`hyperdb-mcp/src/readme.rs`) whenever an MCP tool or its behaviour changes.
- **Planning artifacts live in-repo** under `docs/superpowers/specs/` and `docs/superpowers/plans/` so the rationale is reviewable next to the change.

## Git and publishing

- **Commit and push only when asked.** Branch first when on `main`. Stage with explicit `git add <paths>`, never `-A`. Approval for one outward-facing step (a commit) is not approval for the next (a push, a PR).
- **Conventional commits** (`<type>(<scope>): <subject>`), because release-please derives versions and changelogs from them; see CONTRIBUTING.md. A routine `hyperd` bump is `fix(bootstrap):`, and a fix to release plumbing uses `ci:` or `fix:` so the next version is a patch, not a minor (as in the v0.7.2 npm fix).
- **Never commit** `.hyper` files, `hyperd*.log`, secrets, or large binaries (GitHub keeps orphaned objects reachable via `refs/pull/*/head`).
- **Security reports** go through [SECURITY.md](../../SECURITY.md), not public issues.
- **Account and PR mechanics:** [dev-environment.md](dev-environment.md#github-accounts).

## Act in the same turn you announce

If you say you are about to do something ("writing the plan now", "running the tests now") and the tool call is available, make it in that same turn. Ending a turn on an announcement leaves the harness waiting on a deliverable that never arrives and reads as a timeout. Likewise write large files in bounded chunks (header first, then append one section per edit) instead of one enormous write; both failure modes caused repeated stalls on a large task.

## Token-budget practice

Agent runs on this repo are long; cost discipline matters.

- **Sonnet for doing, Opus for judging.** Implementation, tests, docs and publishing run on Sonnet; review and surface mapping run on Opus because a confidently wrong verdict or map propagates. Reserve top reasoning effort for the final adversarial sweep, reconciling contradicting reviewers, or a subtle root cause.
- **One deep review per PR**, at the end, plus the fast reviewer per iteration on multi-step plans. Do not run both reviewers on every small change.
- **At most two failed attempts, then stop** and report what you tried and what you saw; do not keep burning tokens on a third variation of the same idea.
- **Targeted tests while iterating** (`cargo test -p <crate> <test_name>`), the full gate **once** before the PR. Do not re-run the whole workspace after every edit.
- **Do not delegate mechanical edits**; a main-thread edit is faster than briefing an agent. Delegate parallel research and independent verification.
- **Match the rig to the job.** A heavyweight multi-phase pipeline for a few-file change failed on infrastructure twice; building directly and reviewing at the end delivered the same quality. Say so when a task is framed heavier or lighter than it needs to be. See [agent-workflow.md](agent-workflow.md).
