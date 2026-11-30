# Maintainer knowledge base

Working knowledge for building, testing, releasing and developing
hyper-api-rust that is not in the repo's user or contributor docs: procedures
as actually practised, gotchas with their cause and fix, standing rules, the
agent-team workflow, design history, and the state of in-flight work. It was
collected on 2026-11-30 from the maintainer's notes and Claude Code memories so
work can continue on any machine.

Read [AGENTS.md](../../AGENTS.md) first; it stays the source of truth for
architecture, build commands and conventions. These files add to it and link
to it rather than repeating it. Load a file only when its topic comes up.

| File | Read when |
| --- | --- |
| [working-rules.md](working-rules.md) | Before any change: gates, evidence rules, git and budget practice |
| [in-flight.md](in-flight.md) | Resuming work: open PRs, decisions already made, next steps |
| [release-runbook.md](release-runbook.md) | Cutting or recovering a release; release history |
| [hyperd-engine.md](hyperd-engine.md) | Bumping the `hyperd` pin, benchmarking, engine quirks |
| [dev-environment.md](dev-environment.md) | Setting up a machine; local tooling gotchas |
| [debugging-and-testing.md](debugging-and-testing.md) | A test fails or flakes; diagnosing `hyperd`-backed failures |
| [mcp-development.md](mcp-development.md) | Changing `hyperdb-mcp` tools, README, budgets, daemon |
| [design-history.md](design-history.md) | Touching an area again: why it is the way it is |
| [agent-workflow.md](agent-workflow.md) | Running an agent team on a plan-driven change |
| [roles/](roles/) | Briefs to paste into a dispatched agent (engineer, tester, researcher, reviewer, writer, doc-editor, publisher) |

## Keeping it current

- One topic per file; conclusion first; gotchas as **symptom → cause → fix**.
- When a fact changes, edit it in place and drop the stale version.
  `in-flight.md` is a snapshot: update or prune it as PRs land.
- This branch is public. Never add internal identifiers, closed engine source
  details, security findings (those go through [SECURITY.md](../../SECURITY.md)),
  secrets, or personal data.
- Lint before committing: `npx markdownlint-cli2 ".claude/maintainer/**/*.md"`.
