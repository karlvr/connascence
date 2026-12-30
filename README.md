# Connascence

An agent skill that helps a coding agent judge and reduce the coupling between code components. It uses the connascence taxonomy.

Two components are *connascent* when a change to one of them makes a change to the other necessary. The skill gives the agent:

- the nine forms of connascence, from the weakest to the strongest,
- a method to rank the severity of each form by its strength, locality and degree,
- instructions for how to apply the taxonomy when the agent writes, refactors or reviews code,
- instructions for documentation and code comments, so that they do not repeat details that change in other places.

The skill works with Claude Code, Codex and other agents that support [Agent Skills](https://agentskills.io).

## Install

### Claude Code

```
/plugin marketplace add karlvr/agent-plugins
/plugin install connascence@karlvr
```

### Codex

```
codex plugin marketplace add karlvr/agent-plugins
```

Then open `/plugins` in Codex and install **connascence**.

### Other agents

Use the [skills CLI](https://skills.sh):

```
npx skills add karlvr/connascence
```

### Manual installation

Copy the `skills/connascence` folder into the skills folder of your agent. For example, for Claude Code:

```
git clone https://github.com/karlvr/connascence
cp -R connascence/skills/connascence ~/.claude/skills/
```

## Make the agent use the skill

An agent loads a skill when the description of the skill matches the task. Coding tasks are very general, so the match can be inconsistent. To make the agent use the skill reliably, add this line to your global instructions file:

```
Always consider connascence when working on code and documentation. Load the `connascence` skill when you design, refactor or review code, or write documentation or code comments.
```

| Agent | Global instructions file |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |

## Updates

The plugin does not have a version number. Each commit to this repository is a new version.

- **Claude Code:** Auto-update is off by default for marketplaces that Anthropic does not publish. To turn it on, run `/plugin`, open **Marketplaces**, select **karlvr**, and turn on auto-update. To update manually, run `claude plugin update connascence@karlvr`.
- **Codex:** Run `codex plugin marketplace upgrade karlvr`.
- **skills CLI:** Run `npx skills update`.

Claude Code and Codex do not tell you when a new version is available. If you want a notice, watch this repository on GitHub.

## Credits

Meilir Page-Jones defined connascence as a measure of coupling in the 1990s. Jim Weirich made the idea popular in his conference talks. [connascence.io](https://connascence.io) gives a good summary.

## License

[MIT](LICENSE)
