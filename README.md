# HotRepo for AI agents

[HotRepo](https://hotrepo.ai) tracks GitHub Trending plus its own board of fast-growing new repositories, and writes an in-depth review of each project. This repository connects your AI agent to it:

- the **HotRepo MCP server** (`https://hotrepo.ai/mcp`): trending boards, reviews, search, topics, weekly digests and monthly reports, similar projects, star history, comparisons, and your saved projects on hotrepo.ai;
- the **`hotrepo` skill**: tells the agent when HotRepo is the right source and which tool to call.

Then ask things like *"what's trending in Rust this week?"*, *"is owner/repo worth trying?"* or *"alternatives to X"*.

## Install

**Claude Code**

```
/plugin marketplace add hotrepo-ai/hotrepo
/plugin install hotrepo@hotrepo
```

**Codex**

```
codex plugin marketplace add hotrepo-ai/hotrepo
codex plugin add hotrepo@hotrepo
```

**Gemini CLI**

```
gemini extensions install https://github.com/hotrepo-ai/hotrepo
```

**Other agents**: add the skill with `npx skills add hotrepo-ai/hotrepo -g`, and add `https://hotrepo.ai/mcp` as a remote MCP server (Streamable HTTP) the way your client does it. Or just tell your agent: *Set up https://hotrepo.ai/SKILL.md*.

If you added the HotRepo MCP server by hand before, remove that one so the tools don't show up twice (for example `claude mcp remove hotrepo --scope user`).

## Sign in

The first time a HotRepo tool runs, a hotrepo.ai page opens in your browser: sign in with GitHub or Google and click Approve. No API key to copy. (Clients without OAuth can use a key from https://hotrepo.ai/account, sent as `Authorization: Bearer <key>`.)

## Pricing

Tool calls use HotRepo credits. New accounts get free credits to start, and credits never expire. Details: https://hotrepo.ai/mcp-server

## Support

support@hotrepo.ai
