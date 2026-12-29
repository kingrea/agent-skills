# agent-skills

Four skills for planning work and handing it to coding agents, and one for auditing cluttered screens. They live in `skills/`, one folder each, in the standard `SKILL.md` format, so Claude Code and other agents can use the same files.

| Skill | Use it when |
|---|---|
| `plan-writing` | Writing or reviewing a plan before it is broken into tasks |
| `plan-decomposition-into-beads` | Turning a plan into a dependency graph of beads |
| `beads-writing` | Writing one bead so an agent with no other context can do it |
| `beads-orchestrate` | Running subagents over an epic's beads |
| `disclosure-audit` | Working out what to cut, merge or hide on a cluttered screen |

## Install in Claude Code

```
/plugin marketplace add kingrea/agent-skills
/plugin install planning@kingrea-agent-skills
```

To install from a local clone instead, give its path to `marketplace add`.

The skills then appear as `planning:plan-writing`, `planning:beads-writing` and so on. To pick up later changes, run `/plugin marketplace update kingrea-agent-skills`.

## Install in other agents

For agents that read `.agents/skills`, use the Skills CLI:

```
npx skills add kingrea/agent-skills -g
```

`-g` installs for your user instead of into the current project. `npx skills update` picks up later changes.

## Changing a skill

Edit the `SKILL.md` in `skills/<name>/`. The `name` and `description` at the top decide when an agent reaches for the skill, so keep the description specific about when to use it. Raise `version` in `.claude-plugin/plugin.json` when you change a skill, so installed copies know there is an update.
