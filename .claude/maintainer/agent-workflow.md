# Agent-team workflow ("Harness") for this repo

How the maintainer runs agent teams on hyper-api-rust: operator-gated, role-separated, with the main thread as command centre. The rule underneath it all is **doer is not validator is not merger**: the agent that writes a change never declares it ready, and the agent that ships it neither wrote nor graded it. Read this before dispatching sub-agents or authoring a workflow; the per-role briefs are in [roles/](roles/), and the cost and honesty rules are in [working-rules.md](working-rules.md).

## Principles

1. **Hub and spoke.** Agents talk only to the main thread, never to each other. The main thread briefs, reads each report and reconciles. Agents that never saw the conversation give an independent read; that blindness is deliberate.
2. **Reviewers see nothing you do not paste.** Brief them with full context and concrete acceptance criteria ("this `rg` must return zero matches", "this method must still exist", "doc-warning diff against baseline must be empty"). Vague prompts get vague reviews.
3. **Don't delegate mechanical edits.** A main-thread `Edit` is faster than briefing an agent. Delegate parallel research and independent verification.
4. **Reconcile, don't merge.** When reviewers disagree, judge each finding on its merits: the deeper reviewer is usually right on architecture and cross-file consistency, the faster one on line-level mechanics. A reviewer's "Critical" can be a false positive; open the file before acting.
5. **A clean review is a tripwire passed, not a proof.** Keep the deep final sweep even when every iteration came back clean.
6. **Max three parallel researchers**, one orthogonal question each; beyond that, overlap and diminishing returns.
7. **Right-size the rig.** Small, well-understood changes need a build-then-review loop, not five phases.

## Which agent when

Only public Claude Code agents and plugins are named here.

| Need | Agent |
|---|---|
| Read-only search/mapping | `Explore` (built in); up to 3 in parallel |
| Decompose a non-trivial refactor | `Plan` (built in); expect to edit about half of its output |
| Fast adversarial review (line-level mechanics, checklists) | `feature-dev:code-reviewer` (from the `feature-dev` plugin) |
| Deep adversarial review (architecture, cross-file consistency, security, over-engineering) | a larger-model reviewer such as the built-in `code-review` agent, or a general-purpose agent on Opus briefed with [roles/reviewer.md](roles/reviewer.md) |
| Implementation, tests, prose, shipping | a general-purpose agent on Sonnet briefed with the matching role file |

The role files are operating briefs the main thread pastes into a dispatch; they are not registered agent types.

## Model and effort

- **Opus for judgment:** reviewer (always), researcher, plan review, the final pre-merge sweep, any output you will not re-verify yourself.
- **Sonnet for doing:** engineer, tester, writer, doc-editor, publisher. A Sonnet doer is fine precisely because an Opus reviewer gates it.
- **Per-iteration review uses the fast reviewer**; the deep Opus sweep happens once, at the end.
- **Effort:** raise to the top tiers only where being wrong is expensive (final sweep, reconciling contradicting reviewers, security-sensitive review, a subtle root cause). Mechanical doer stages run at default effort.
- **Exhaustive multi-agent workflows** (fan-out finders, adversarial multi-vote verification, loop-until-dry) are an explicit opt-in for audits and broad migrations, not the default for a non-trivial task.

## The 5-phase pattern (plan-driven, large changes)

Any work that starts from a written plan counts as large. Small changes skip the plan and use only the build, gate, fast-review, commit loop.

| Phase | Who | What |
|---|---|---|
| 0. Surface mapping | `Explore` x1-3, parallel | Precise inventory: `file:line`, exact symbols, cross-crate dependency map. Re-read the load-bearing lines yourself before acting. |
| 1. Draft plan | main thread | Write the plan file: context, critical files, iterations with bite-sized steps, verification commands, risks. Specs and plans are committed under `docs/superpowers/specs/` and `docs/superpowers/plans/`. Author long plans in chunks (header, then one appended section per edit). |
| 2. Adversarial plan review | **both** reviewers, parallel (one message, two agent calls) | "Find every flaw": ambiguous line ranges, wrong premises, scope creep, stale baselines, architectural concerns, missed downstream impact. The highest-leverage step; it prevents the iteration-1 abort-and-replan cycle. |
| 3. Revise plan | main thread | Edit the plan in place; do not dispatch more agents. If findings change scope materially, ask the human first. |
| 4. Execute per iteration | main thread (or engineer) + fast reviewer | Edit, run the gate (fmt, clippy, build, targeted tests), one fast review against explicit acceptance criteria, fix Critical and Important, commit with explicit paths. |
| 5. End-to-end and final sweep | main thread + **both** reviewers, parallel | Full workspace gate and real-tool smoke tests, then the dual sweep on the integrated branch, then 0-2 fix commits and a re-run. Then ship via the publisher role. |

The in-repo driver [`.claude/workflows/plan-to-release.js`](../workflows/plan-to-release.js) encodes this as a resumable workflow (vet, execute, sweep, release, smoke) so one missed turn cannot gate the pipeline.

## What the phases caught in practice

- **Final sweep, doc drift:** on the KV/MCP change the deep reviewer found four accuracy defects the per-iteration reviewer never flagged (a changelog contradicting both the code and its own test, a wrong migration example, a hard-coded "released as 0.7.0", a missing cross-process caveat). Cross-file consistency is visible only on the integrated whole.
- **Removed public surface:** the fast reviewer said "yes"; the deep one noticed a reshaped public module with no changelog entry. In a sweep, diff the base revision's `pub` items against the `[Unreleased]` Removed/Changed bullets.
- **Defanged verifier:** a workflow verify stage had a schema bug that made every verifier a no-op while still looking like review. Re-verifying by hand caught two real defects (a closure that would not compile, a test asserting the wrong total). Assert the verifier's output shape and fail loudly when it is empty.
- **Release smoke test:** the connected MCP was version-pinned and would have "passed" against the previous release; gating on the self-reported version caught it ([release-runbook.md](release-runbook.md#post-release-smoke-test-npm)).

## Dispatch sizing

- Researchers: up to 3 in parallel, one question each, citing `file:line`.
- Reviewers: one fast reviewer per iteration; both reviewers (parallel) at plan review and the final sweep; a single deep reviewer is enough for a small PR.
- Doers: one engineer per iteration; a tester dispatched only for a regression that needs a proven-red test or a new seam.
- Background and long-running agents: have them return a summary and write large reports to a file in `/tmp` so they cannot flood the main context; the in-context return still drives routing.

## Self-evaluation

After each plan-driven change, note in one or two sentences which phases caught real defects, which stayed silent, and whether any defect surfaced after merge (the strongest signal that a checkpoint is missing). Propose a change to this workflow only after a pattern across two or three changes, with the observation, the exact proposed wording, and the trade-off; a single anomaly is better fixed in the per-iteration checklist or the plan template.
