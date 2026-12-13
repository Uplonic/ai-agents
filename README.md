# Uplonic AI agents

<a href="https://www.claudeai.directory/launches/uplonic" target="_blank" rel="noopener"><img src="https://www.claudeai.directory/badge/uplonic?theme=dark" alt="Uplonic - Listed on Claude AI Directory" width="220" height="54" /></a>

Ready-made AI agents for [Uplonic](https://uplonic.com) — the social media workspace that schedules and publishes videos and posts to YouTube, TikTok, Instagram, Facebook, LinkedIn, Threads, Pinterest and Bluesky.

Connect Claude, ChatGPT, Cursor or your own agent to the Uplonic MCP server, pick an agent, and ask in plain words. No prompt engineering needed.

| Agent | What it does | Access |
|---|---|---|
| **Publisher** | Gets a video or post out to the right channels at a good time, with text tailored to each network. | read + write |
| **Weekly planner** | Turns your idea board, past winners and calendar gaps into a week of content — and schedules it once you approve. | read + write |
| **Analyst** | Explains what is working across your channels in plain words — read-only, it never changes anything. | read-only |
| **Community manager** | Works through unanswered comments with on-brand reply drafts, and sets up comment-to-DM automations. | read + write |
| **Troubleshooter** | Finds failed or stuck posts, explains why in plain words, and retries them safely. | read + write |
| **Client manager** | For agencies: sends content for client approval, follows the decisions, and delivers performance reports. | read + write |

Every agent asks before it changes anything, never picks TikTok visibility for you, and only acts in the workspace you name.

## 1. Connect Uplonic

You need an Uplonic account (the free plan works): [sign up](https://uplonic.com/register). The MCP server URL is:

```
https://api.uplonic.com/mcp
```

Setup per client: [https://uplonic.com/integrations/mcp](https://uplonic.com/integrations/mcp).

## 2. Use an agent

### Claude Code — plugin (server + all six agents in one step)

```
/plugin marketplace add Uplonic/ai-agents
/plugin install uplonic@uplonic
```

Then run `/mcp` to sign in to Uplonic, and ask: *“use the uplonic-publisher agent to schedule my latest video”*.

### Claude (claude.ai / desktop) — no install

Once Uplonic is connected, the agents come with it as MCP prompts served by Uplonic (always up to date) — pick one from the prompt menu of your Claude app, if it shows MCP prompts. To use one as a Skill instead, zip a folder from [`claude-skills/`](claude-skills/) and upload it under *Settings → Capabilities → Skills*.

### Claude Code — prompts without the plugin

`/mcp__uplonic__agent_publisher`, `/mcp__uplonic__agent_analyst`, … (after `claude mcp add --transport http uplonic https://api.uplonic.com/mcp`). Or copy a file from [`agents/`](agents/) to `.claude/agents/`.

### Cursor

Copy a file from [`cursor/rules/`](cursor/rules/) to your project's `.cursor/rules/`, and add the server from [`.mcp.json`](.mcp.json).

### ChatGPT, n8n, your own agent

Use the plain instructions in [`prompts/`](prompts/) as the system prompt / project instructions, with the MCP server URL above.

## Try it

- **Publisher:** “Schedule my latest video to every connected channel at the best time this week.”
- **Weekly planner:** “Plan next week for all my channels — 4 posts, using what performed best last month.”
- **Analyst:** “How did my channels do last week compared with the week before?”
- **Community manager:** “Show me this week's unanswered comments and draft replies.”
- **Troubleshooter:** “Did anything fail to publish this week? Fix what you can.”
- **Client manager:** “Send this week's videos for the client's approval in the Acme workspace.”

## About this repo

The files are generated from Uplonic's source on every release — pull requests can't be merged here, but issues and ideas are welcome. Text is MIT-licensed; “Uplonic” is a trademark and isn't covered by the license.
