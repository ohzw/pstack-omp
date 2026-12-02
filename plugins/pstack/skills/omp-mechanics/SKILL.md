---
name: omp-mechanics
description: The pstack-specific OMP amendments that sit outside live worker dispatch. Read it after `skill://poteto-mode`; use `skill://pstack-omp` for task, vibe, eval, and runtime mechanics.
disable-model-invocation: true
---

# OMP mechanics

`skill://pstack-omp` is the sole live task, vibe, eval, and runtime contract. Read it before dispatch. This skill keeps only the OMP amendments that belong to specific pstack workflows. It does not restate wire fields, batch shapes, result resources, or process lifecycle.

## Review workflows

The `arena` and `interrogate` workflows need independent contexts. `architect` hands a large or contested design to `arena`, and `reflect` runs as one agent. Resolve their canonical roles through `skill://pstack-omp` and their seat models through [Model routing](#model-routing). Record the resolved model or fallback evidence. If only one family is available, keep the independent contexts and report weaker diversity. If independent execution is unavailable, report the blocked gate.

## LSP and debugging

For `bug-fix`, use `lsp` action `definition` and `references` to narrow a suspect value before runtime evidence. The tool is present only when `lsp.enabled` and the session's `enableLsp` both allow it, so treat its absence as a session-wide condition rather than a parent-or-child ownership question.

When program state is unclear, use the `debug` tool before custom logging. With `debug.enabled` on, launch the reproduction, set a breakpoint, step with `step_over` and `step_in`, and read state with `evaluate`. Fall back to logging only when the tool or adapter is unavailable.

## Feature and refactoring

For `feature`, run the project's typecheck and lint lane with `lsp` action `diagnostics` when the server is live. Name concrete files or a capped glob. A server failure is not proof of a clean result. Without LSP, use the project's own checks.

For `refactoring`, use `lsp` action `references` for a rename inventory and action `rename` for the edit. Use action `rename_file` for a module move, then action `diagnostics` on the named files. Search prose and string literals separately. Without LSP, use a project-wide symbol search.

## Multi-phase plans

The playbook ships no checker script. The plan file is the deliverable. Each live box names the OMP lever that drives the real surface, the `browser` or `computer` eval prelude for a UI or a named bash process with a `ready` check for a CLI or TUI, as `skill://pstack-omp` maps them.

## Make Bot UI

Read `references/make-bot-ui-on-omp.md` before starting. The upstream Grok Bot webhook routine has no OMP equivalent, so do not create one.

## TypeScript

OMP does not auto-attach a skill from `globs`. Read `skill://typescript-best-practices` before editing a `.ts` or `.tsx` file.

## Model routing

`/skill:setup-pstack` writes `~/.omp/agent/rules/pstack-models.md`, an always-applied rule with one line per role, and turns on `task.perCallModel`. The labels are upstream's: `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose`, `swarm workers`, and the panel lists `arena runners`, `arena cross-judge pool`, and `interrogate reviewers`. Each value is one exact `provider/model-id[:level]` selector, or `inherit-parent`. A panel line is a comma-separated list, one seat per entry.

For a spawn that names a role:

1. Read the role's line. A panel spawns one item per entry.
2. When `task.perCallModel` is `on` and the entry is a selector, pass it as that item's `model`. The item omits `agent` for the default worker or names an agent with no `task.agentModelOverrides` entry, because omp fails a per-call `model` for an agent the operator pinned. A playbook delegate that names `poteto-agent` follows the same rule.
3. With no rule, no line, an `inherit-parent` entry, or `task.perCallModel` not `on`, leave the item's `model` out. The agent's `task.agentModelOverrides` entry, then its frontmatter model, then the parent chat model applies.
4. If preflight rejects a selector, never pass it again. Follow the calling skill's fallback, then leave the item's `model` out, and say so.

omp approves a per-call model only when a chat role in `modelRoles` or the selected agent's own frontmatter routes to it, and `task.perCallModelAllow`, when set, lists it. A per-call worker never falls back to another model, so an unavailable model fails the spawn rather than silently changing the panel. `:level` is clamped to the model's supported levels and to `task.maxEffort`. The `thinking` list in `omp models --json` names each model's levels.

Without the rule, a model is chosen per agent instead: add an entry under `task.agentModelOverrides` in `~/.omp/agent/config.yml`. The key is the exact agent name from the live roster. The value is a selector from `omp models --json`, or `@<alias>` for an alias you define under `modelRoles`. `auto` and `inherit-parent` are not values there. omp stores an entry without checking it, so a bad value fails only at spawn. Entries apply to new sessions, and an override cannot create an agent.

A review panel in `arena` or `interrogate`, including the `arena` cross-judge, gives a second opinion only when its seats resolve to different model families. With no rule, every panel seat without a frontmatter model or override runs on the parent session's model. Check the model each seat resolves to before you trust a panel verdict.

## Session store

Before `recall`, `reflect`, `eval`, `session-pickup`, `show-me-your-work`, or `automate-me` reads transcripts, read `references/session-store-on-omp.md`. It owns root resolution, workspace bucket encoding, and the live history format.

## Upstream text that does not apply

- `poteto-mode` warns against Cursor's built-in `babysit` skill. OMP has no such skill, so the warning is inert.
- `bugbot-triage` still applies to OMP's security reviewer and other review comments.
- `make-bot-ui` names `api2.cursor.sh` and the Grok Bot routine panel. Neither maps to OMP.
- `worktree-cleanup` here is stricter than upstream. It removes each approved worktree with plain `git worktree remove`, keeps the worktree when git refuses, and never uses `--force`, `rm -rf`, or `git worktree prune`.
