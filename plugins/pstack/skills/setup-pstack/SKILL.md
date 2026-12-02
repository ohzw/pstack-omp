---
name: setup-pstack
description: Configure which models pstack uses per role and at what reasoning budget on omp. Detects the models omp approves for a spawn, writes an always-applied rule at `~/.omp/agent/rules/pstack-models.md`, and turns on per-call model selection. Use for /skill:setup-pstack, "configure pstack models", "pstack budget", or changing pstack's model choices.
---

# Setup pstack

Write `~/.omp/agent/rules/pstack-models.md`, an always-applied rule that sets pstack's model per role, and the `~/.omp/agent/config.yml` settings that let a spawn carry that model. [Model routing](../omp-mechanics/SKILL.md#model-routing) says how the skills read the rule.

## Steps

### 1. Detect available models

A spawn can carry a model only when omp approves it. The operator's chat roles approve their models: read `modelRoles` with `omp config get modelRoles --json`. Each value names one model as `provider/model-id`, optionally with a `:level` suffix, and that model is approved at any level. Resolve a value without a provider with `omp models find <id>`. A value containing `*` or `?` approves nothing. Non-chat roles such as `image`, `web`, and `judge` approve nothing. If `task.perCallModelAllow` is set, a model must also appear there, compared literally as `provider/model-id`.

These approved models are the detected set. A model the user names that is not in it needs `omp models find <id>` to confirm it exists, then a grant in step 5. Read each model's supported levels from the `thinking` list in `omp models --json`. Never write a model you have not confirmed. `inherit-parent` is always valid.

### 2. Load current state

If `~/.omp/agent/rules/pstack-models.md` exists, read it and treat its `# budget` line and its role values as the current choices. Otherwise start from the defaults in step 3. A line whose role is not in step 5 is from a retired role. Drop it.

Read `task.perCallModel`, `task.perCallModelAllow`, and `task.agentModelOverrides`. A per-call `model` fails for an agent that has a `task.agentModelOverrides` entry. pstack passes role models to the default worker (the `task` agent) and to `poteto-agent`, so an override entry for either one blocks its role models. Name each such entry to the user.

### 3. Budget, map, and confirm

**(a) Ask for a budget.** Use the `ask` tool. Offer these three options with these exact labels, and name the current budget when the rule records one. With no rule, say that `large` matches the defaults.

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) Apply it.** Build the working table from the defaults, and on a re-run keep any role the user changed by model, list, or `inherit-parent`. The defaults:

- `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, and `judgment and prose`: your strongest judgment model in the detected set, at `xhigh`.
- `swarm workers`: your default judgment model, at `high`.
- `arena runners` and `interrogate reviewers`: three detected models from three different vendors where the set has them, at `high`, starting with the strongest judgment model.
- `arena cross-judge pool`: the same models in preference order, at `high`.

A family is the model id with its version numbers and `:level` removed. A vendor is the company that trains the model, whichever provider id serves it, so two families from one lab are one vendor. Each role's target level is its default's level moved by the budget: `large` keeps it, `medium` lowers it one step, and `small` lowers it two steps, on the ladder `xhigh` > `high` > `medium` > `low`. No role runs above `xhigh`, and a target at the bottom of the ladder stays there. Set the `:level` of every selector in the role, panel entries included, to the role's target. If the model's `thinking` list lacks that level, use its highest listed level at or below the target, else mark the role as needing a choice. A model with no `thinking` list takes no `:level`. `inherit-parent` does not change.

**(c) Show the roles and confirm.** Show every role with its value, marking any model not in the detected set as needing a choice. Also list each line step 2 dropped and each blocking override entry. Ask with `ask` whether to accept as-is or change specific roles, offering the detected models at `xhigh` or below plus `inherit-parent`, which runs the role on the parent chat model. For panel roles (`arena runners`, `interrogate reviewers`) the value is a list, and one subagent runs per entry, `inherit-parent` entries included, so the list length sets the count. `arena cross-judge pool` is also a list, but Arena runs one judge. It tries only entries from a vendor other than the parent's, in list order, so order it by preference. An `inherit-parent` entry never judges. `swarm workers` is the default model for every worker unless a race or comparison assigns another model per arm.

### 4. Validate

Every selector written must be one exact `provider/model-id`, optionally with one `:level` at `xhigh` or below, naming a model in the detected set or one the user approved for a grant in step 5. `inherit-parent` always passes. If a chosen model is not available, stop and ask again.

### 5. Write the rule and the settings

Write `~/.omp/agent/rules/pstack-models.md` with `alwaysApply: true`, the `# defaults: omp-1` line, a `# budget` line with the chosen label and the level that label names, and one line per role, using the same labels poteto-mode uses. Overwrite the whole file so re-runs stay idempotent. Shape, with the operator's own selectors in place of the placeholders:

```
---
description: pstack per-role model choices
alwaysApply: true
---
# pstack model configuration. One line per role, each value an exact `provider/model-id[:level]` selector.
# Delete a line to run that role on its agent's configured model, then the parent chat model.
# `inherit-parent` as a value: the role runs on the parent chat model, so the task item carries no `model`. Entries in a panel list still count toward its fan-out.
# defaults: omp-1
# budget: large (xhigh)
feature, refactoring: <provider>/<strongest-judgment-model>:xhigh
bug-fix: <provider>/<strongest-judgment-model>:xhigh
perf-issue: <provider>/<strongest-judgment-model>:xhigh
hillclimb: <provider>/<strongest-judgment-model>:xhigh
judgment and prose: <provider>/<strongest-judgment-model>:xhigh
arena runners: <vendor-a-model>:high, <vendor-b-model>:high, <vendor-c-model>:high
arena cross-judge pool: <vendor-a-model>:high, <vendor-b-model>:high, <vendor-c-model>:high
swarm workers: <provider>/<default-judgment-model>:high
interrogate reviewers: <vendor-a-model>:high, <vendor-b-model>:high, <vendor-c-model>:high
```

Then update `~/.omp/agent/config.yml`, showing the user each change before you make it:

- Set `task.perCallModel` to `on` with `omp config set task.perCallModel on`. Without it every role runs on its agent's configured model, and the rule changes nothing.
- For a written model that no chat role approves, add a chat role under `modelRoles` whose value is that model's `provider/model-id`, named `pstack-` plus the model id with every character outside `a-z0-9` replaced by `-`. `modelRoles` takes a whole record, so read the current one, add the entry, and write it back with `omp config set modelRoles '<json>'`.
- If `task.perCallModelAllow` is set, add each written model's `provider/model-id` that it lacks.
- Leave `task.agentModelOverrides` alone. Report each blocking entry from step 2 again, and say the user removes it when they want that agent to take its role model.

### 6. Confirm

Tell the user the rule and settings were written and that they apply to new sessions. Re-running this skill updates them in place.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /skill:create-verification-skill." On yes, invoke `/skill:create-verification-skill`. On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with /skill:create-formal-verification-skill." On yes, invoke `/skill:create-formal-verification-skill`. On no, move on without pushing.
