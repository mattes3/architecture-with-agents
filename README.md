# Architecture with agents

This repo holds skills and other tools for doing software architecture with coding agents. The applications built with them live in their own repos.

The tools support a documentary video series by [Matthias Bohlen](https://mbohlen.de) about what happens when he tries to teach a coding agent his understanding of software architecture.

## Skills

- [lasr-top5-challenger](skills/lasr-top5-challenger/SKILL.md): find the top 3 to 5 quality goals of a codebase or a new app idea by playing the Top-5 Challenger card game from [LASR](https://www.lasr-reviews.org/). The agent moderates, you decide.

## Installation

The repo is a plugin marketplace. Installed as a plugin, the skills update themselves. Pick one route per agent: installing both the plugin and a copy gives you every skill twice.

**Claude Code**

```
/plugin install architecture-with-agents --marketplace mattes3/architecture-with-agents
```

On Claude Code older than 2.1.275, add the marketplace first:

```
/plugin marketplace add mattes3/architecture-with-agents
/plugin install architecture-with-agents@mbohlen
```

**Codex**

```bash
codex plugin marketplace add mattes3/architecture-with-agents
codex plugin add architecture-with-agents@mbohlen
```

**GitHub Copilot CLI**

```bash
copilot plugin marketplace add mattes3/architecture-with-agents
copilot plugin install architecture-with-agents@mbohlen
```

In VS Code, run **Chat: Install Plugin From Source** and enter `https://github.com/mattes3/architecture-with-agents`.

**Gemini CLI** (manual updates)

```bash
gemini skills install https://github.com/mattes3/architecture-with-agents.git --path skills
```

**Any other agent** (manual updates): copy a folder from `skills/` into the folder your agent reads skills from, or use [skills.sh](https://skills.sh):

```bash
npx skills@latest add mattes3/architecture-with-agents
```

## Licence

[MIT](LICENSE), except for skills that carry their own licence:

- `lasr-top5-challenger`: [CC BY-SA 4.0](skills/lasr-top5-challenger/LICENSE.md), because it is adapted from LASR by Stefan Toth and Stefan Zörner.
