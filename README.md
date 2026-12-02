# pstack-omp

pstack-omp ports Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack) from
Cursor to [oh-my-pi](https://github.com/can1357/oh-my-pi) (`omp`). It is for omp users who want
pstack's `poteto-mode` router, its playbooks for bug fixes, features, reviews, and shipping, and its
review panels. The plugin carries the full pstack skill set, its playbooks and principle leaves,
and two extensions.

This repository is a fork of [negoro26/pstack-omp](https://github.com/negoro26/pstack-omp) that
restores upstream's per-role model routing: `setup-pstack` writes one model per role, and each
spawn carries its role's model through omp's per-call `model`.

## Install

```
/marketplace add ohzw/pstack-omp
/marketplace install pstack@pstack-omp
```

Then start a task:

```
/poteto-mode fix the flaky login test and prove it with a passing run
```

`/poteto-mode` pins the router for the session and sends the rest of the line as your first message.
Without model setup, each agent runs on its frontmatter model, then on your chat model.
`/poteto-mode off` unpins the router.

The install loads the skills and both extensions, `potetomode` and `pstackpolicy`. It does not load
the two optional agents. The agent step is in [`plugins/pstack/README.md`](plugins/pstack/README.md).

## Choose models

Run `/skill:setup-pstack`. It reads the models your `modelRoles` approve, asks for a reasoning
budget, and writes `~/.omp/agent/rules/pstack-models.md`, an always-applied rule with upstream's
role lines: `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose`,
`swarm workers`, and the panel lists `arena runners`, `arena cross-judge pool`, and
`interrogate reviewers`. Each value is an exact `provider/model-id[:level]` selector or
`inherit-parent`. It also sets `task.perCallModel: on`, so a spawn can carry its role's model, and
adds a `pstack-*` chat role for any chosen model no role approves yet.

An agent with a `task.agentModelOverrides` entry rejects a per-call model, so remove the entries for
`task` and `poteto-agent` if you want their roles to follow the rule. A role with no line runs on its
agent's override or frontmatter model, then on your chat model.
[Model routing](plugins/pstack/skills/omp-mechanics/SKILL.md#model-routing) in `omp-mechanics` is
the full contract.

## Why this port

- The plugin tree is a build, not a hand-kept copy. `omp-port/sync-upstream.sh` exports upstream
  `cursor/plugins` at the commit in `omp-port/UPSTREAM`, then applies `omp-port/rules.sed` and
  `omp-port/patches/`. `omp-port/check-port.sh` rebuilds that commit and fails when the tree differs.
  It also fails on a rule that drops upstream text nobody reviewed and on a rule that splices its
  match back into the line.
- `.github/workflows/upstream-sync.yml` syncs once a day. It runs `check-port.sh` on `main` and
  against the new upstream commit, builds the sync, runs the gate again on the result, and merges the
  sync pull request only when the build and the gate pass.
- The `pstackpolicy` extension is active from install. It refuses two actions from upstream's pause
  list that a command can show: a force-push to the default branch or to `main`, `master`, or
  `trunk`, and deleting the repository. A forced push whose destination the shell fills in, such as
  `$BRANCH`, is refused too, because the command cannot show it is not trunk. Write the branch name
  out literally and it passes. Everything else passes, merges included, because the port follows
  upstream's pause list and your prompt is the permission to land. The extension reads the checked-out
  branch from the tool call's directory, the session cwd or the call's own `cwd`, and does not follow
  a `cd x && git push` inside the command line. It does not enforce the playbooks. The details are in
  [`plugins/pstack/README.md`](plugins/pstack/README.md).
- The `potetomode` extension pins `poteto-mode` per session. `/poteto-mode on|off|status`,
  `alt+shift+t`, and `omp --poteto` set the pin, and a resumed session keeps its saved state.

## More

`PORTING.md` records every substitution and the re-sync procedure. Licensed MIT, same as upstream,
with Lauren Tan's copyright retained.
