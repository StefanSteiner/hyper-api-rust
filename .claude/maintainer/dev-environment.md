# Developer environment and machine gotchas

Setup traps that cost time on a maintainer workstation: checking Windows-only lints from macOS, npm's release-age quarantine and `npx` shadowing, Claude Code's auto-compact window, which GitHub account to use for upstream work, and keeping disk usage in check. Build and test commands themselves are in [AGENTS.md](../../AGENTS.md); read that first.

## Windows-target clippy on macOS

Windows CI repeatedly failed on helpers, imports or `let mut` that are only used under `#[cfg(unix)]` but not gated (`dead_code`, `unused_imports`, `unused_mut`). CI stops at the first failing targets, so it only shows part of the list. Reproduce all of it locally:

- **Symptom:** `cargo clippy --target x86_64-pc-windows-msvc` fails in `ring`'s build script (`assert.h` not found).
- **Cause:** `ring` wants a real C toolchain for the Windows target.
- **Fix:** clippy never links, so no-op stubs for the compiler, archiver and assembler are enough. The target must be installed (`rustup target add x86_64-pc-windows-msvc`).

```bash
mkdir -p /tmp/fakebin
for t in fakecc fakear nasm; do
  printf '#!/bin/sh\nexit 0\n' > /tmp/fakebin/$t
  chmod +x /tmp/fakebin/$t
done

PATH=/tmp/fakebin:$PATH \
CC_x86_64_pc_windows_msvc=/tmp/fakebin/fakecc \
AR_x86_64_pc_windows_msvc=/tmp/fakebin/fakear \
CARGO_TARGET_DIR=/tmp/wintarget \
  cargo clippy --workspace --all-targets --all-features --keep-going \
  --target x86_64-pc-windows-msvc -- -D warnings
```

`--keep-going` shows every failing target at once. Limits: no doctests, and it uses your local toolchain rather than CI's. The separate target dir is several GB; delete it afterwards.

## npm quarantine and `npx` shadowing

- **`min-release-age`:** if `~/.npmrc` sets `min-release-age=7`, npm refuses to select any version published fewer than 7 days ago. Symptom: `ETARGET ... No matching version found for <pkg>@<range> with a date before <date>`, or `npm update` stalls at the last older version. `npm config get before` still prints `null` (the cutoff comes from `min-release-age`), and `npm view <pkg> versions` still lists the new version.
  It bites when bumping to a freshly published security patch (a Dependabot npm bump of `nanoid` was capped one patch behind for this reason). Options: wait until it ages out, or pass `--min-release-age=0` for that one command, which deliberately bypasses a supply-chain control, so do it only knowingly. CI and Dependabot do not apply the local policy.
- **`npx -y <pkg>` stuck on an old version:** `npx` resolves a **local** `node_modules` (walking up from the cwd) and a **global** install *before* contacting the registry, so the quarantine is irrelevant when a shadow exists. Symptom: the `hyperdb-mcp` server launched through `npx` reports an old `hyper_rust_api_version` from the `status` tool while a newer release is published.
  Cause seen: a stray `package.json` plus `node_modules` in a parent directory of the working directory, and separately a global `hyperdb-mcp` install. Diagnose: `ps aux | rg hyperdb-mcp` shows the real binary path (under a `node_modules` or global prefix means a shadow); `npm ls -g hyperdb-mcp`. Fix: remove the local project, `npm uninstall -g hyperdb-mcp`, `rm -rf ~/.npm/_npx`, then reconnect the MCP server (`/mcp`) because a running session cannot hot-swap its server.
- A config-level `npm_config_min_release_age=0` env override on an MCP server was not confirmed to bypass the `.npmrc` setting; do not rely on it.

## Claude Code auto-compact window

- **Symptom:** a 1M-context model auto-compacts around 200K tokens.
- **Cause:** two env vars in the `env` block of `~/.claude/settings.json` drive the math regardless of the model's real window: `CLAUDE_CODE_AUTO_COMPACT_WINDOW` (was `250000`) times `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` (`80`) gives 200K. The `[1m]` model suffix does not raise it.
- **Fix:** set `CLAUDE_CODE_AUTO_COMPACT_WINDOW` to `1000000` (compaction then fires near 800K), restart Claude Code (settings are read at launch), and check `/context`. Raise the percentage override to compact later.

## GitHub accounts

- Use the **personal** account `StefanSteiner` for every `gh` operation on this project, on both the fork (`StefanSteiner/hyper-api-rust`) and upstream (`tableau/hyper-api-rust`).
  The company-managed GitHub account is rejected on the public upstream repo (`GraphQL: Unauthorized: As an Enterprise Managed User, you cannot access this content`), for `gh pr create`, `gh issue create` and label mutations alike. Switch with `gh auth switch --hostname github.com --user StefanSteiner`, confirm with `gh auth status --hostname github.com`, and leave it active.
- CI runners live on **upstream**, not the fork, so open PRs against upstream. Branch lives in the fork, so the head needs the owner prefix; without it `gh` reports "Head sha can't be blank / No commits between ...":

  ```bash
  gh pr create --repo tableau/hyper-api-rust --base main \
    --head StefanSteiner:<branch> --title "<conventional-commit title>" \
    --body-file .pr-body-<slug>.md
  ```

  Write the body to `.pr-body-<slug>.md` at the repo root and delete it once the PR is open.
- A maintainer account with write access can flip `autorelease` labels and create releases.
- If `gh` is unexpectedly unauthorized, run `gh auth status` before assuming a permissions problem; the active account is the usual cause.

## Disk-space hygiene

Rust target directories dominate disk use here: a separate `CARGO_TARGET_DIR` for the Windows-target clippy run is several GB, each git worktree builds its own `target/`, and the stress baseline wants about 40 GB free. Habits:

- Put throwaway target dirs under `/tmp` and delete them when done.
- Remove worktrees and their `target/` after the branch merges (`git worktree remove`, then `git branch -d`).
- Extracted npm tarballs for post-release verification are about 1 GB; extract under `/tmp` and delete.
- Delete `.hyper` files and `hyperd*.log` test debris (`make clean-test-files`) before committing; never commit them.
- Check free space (`df -h`) before the stress baseline or a full-workspace release-mode build.
