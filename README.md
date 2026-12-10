# Agent Skills

Nine skills for writing, thinking and research. They follow the [Agent Skills](https://agentskills.io) format (a folder with a `SKILL.md`), so they work in Claude and in other agents that load skills. This repository is a read-only mirror: it does not accept changes, and issues are off.

## Skills

The repository is a plugin marketplace named `tonysina-skills` with two plugins, `writing` and `research`. The `research` skills need an agent with subagents and a shell, such as Claude Code.

| Skill | Plugin | What it does |
|---|---|---|
| [beyond-obvious](skills/beyond-obvious/SKILL.md) ([notes](docs/beyond-obvious.md)) | writing | Generates diverse options beyond predictable defaults using verbalized sampling. |
| [farnsworth-rhetoric](skills/farnsworth-rhetoric/SKILL.md) ([notes](docs/farnsworth-rhetoric.md)) | writing | Applies classical rhetorical figures to make existing writing more memorable and persuasive, per Farnsworth's Classical English Rhetoric. |
| [great-demo](skills/great-demo/SKILL.md) | writing | Applies Peter Cohan's Great Demo! method to design, critique and qualify software demonstrations. |
| [human-narrative](skills/human-narrative/SKILL.md) ([notes](docs/human-narrative.md)) | writing | Audits writing for AI-elevated narrative patterns and guides structural rewrites so it reads as human-authored. |
| [humanizer](skills/humanizer/SKILL.md) ([notes](docs/humanizer.md)) | writing | Removes signs of AI-generated writing from text, based on Wikipedia's "Signs of AI writing" page. Began from [blader/humanizer](https://github.com/blader/humanizer) (MIT), see [NOTICE](skills/humanizer/NOTICE.md). |
| [start-with-why](skills/start-with-why/SKILL.md) ([notes](docs/start-with-why.md)) | writing | Creates inspiring content using Simon Sinek's Golden Circle (WHY to HOW to WHAT). |
| [strategic-persuasion-writing](skills/strategic-persuasion-writing/SKILL.md) ([notes](docs/strategic-persuasion-writing.md)) | writing | Generates persuasive language scripts using behavioral influence models (FATE, PCP, Six-Axis) from Chase Hughes' The Behavior Ops Manual. |
| [source-check](skills/source-check/SKILL.md) ([notes](docs/source-check.md)) | research | Verifies factual claims in a draft against primary sources, with one narrow agent per claim. |
| [split-pdf](skills/split-pdf/SKILL.md) ([notes](docs/split-pdf.md)) | research | Reads a long PDF into a structured notes file saved next to it, in chunks of up to 40 pages. |

## Install

### Claude account (claude.ai, Cowork and Claude Code)

A plugin on your Claude account loads in chat and Cowork, and syncs to Claude Code on every device where you sign in with the same account. The sync needs Claude Code v2.1.273 or later and does not run with an API key or on a cloud provider such as Amazon Bedrock.

1. Open the Plugins page: **Plugins** in the sidebar, or [claude.ai/plugins](https://claude.ai/plugins). In the older layout it is **Customize > Plugins**.
2. Select **Add**, then **Add marketplace**, then **Add from a repository**, and enter `tonysina/agent-skills`.
3. Select the `writing` plugin, then **Add**. Do the same for `research`.
4. To get updates: select **Add**, then **Manage marketplaces**, open the menu beside this marketplace and turn on **Sync automatically**. **Check for updates** in the same menu gets the latest version by hand.

The `research` skills load in chat, but their steps run only in Claude Code. Skills are namespaced by plugin: `/writing:humanizer`, `/research:split-pdf`, and so on.

### Claude Code without a Claude account

```
/plugin marketplace add tonysina/agent-skills
/plugin install writing@tonysina-skills
/plugin install research@tonysina-skills
```

### Other agents

| Agent | Install | Notes |
|---|---|---|
| Codex | `codex plugin marketplace add tonysina/agent-skills`, then `codex plugin add writing@tonysina-skills` and `codex plugin add research@tonysina-skills` | |
| Copilot CLI | `copilot plugin marketplace add tonysina/agent-skills`, then `copilot plugin install writing@tonysina-skills` | Copilot loads all nine skills from either plugin, so install only `writing`. |
| Pi | `pi install git:github.com/tonysina/agent-skills` | Pi loads the `skills/` folder of the package. |
| Antigravity | `git clone https://github.com/tonysina/agent-skills ~/.gemini/config/plugins/tonysina-skills`, then create `plugin.json` there with `{"name": "tonysina-skills"}` | Antigravity has no GitHub marketplaces. It loads only the first 24,000 bytes of a skill body, so `humanizer` (about 34,000) is cut short there; its guards and pattern table fall within the first 15,000. |

## Updates

| Agent | How it stays current |
|---|---|
| Claude account and Claude Code | With **Sync automatically** on, the account gets each new version within seconds; Claude Code loads it at its next start |
| Codex | Updates configured git marketplaces and reinstalls plugins at every start, by default |
| Copilot CLI | Set `"autoUpdate": true` on the `tonysina-skills` entry of `extraKnownMarketplaces` in `~/.copilot/settings.json`. Updates at session start |
| Pi | `pi update git:github.com/tonysina/agent-skills` |
| Antigravity | `git pull` in the plugin clone, for example `~/.gemini/config/plugins/tonysina-skills` |

## License

MIT. See [LICENSE](LICENSE).
