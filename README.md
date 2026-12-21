# Salience Logs plugins

Plugins that connect [Cursor](#cursor), [Gemini CLI](#gemini-cli), [Claude](#claude) and [Antigravity](#antigravity) to [Salience](https://salience.com) through the official hosted Salience MCP server at `https://mcp-logs.salience.com/mcp`.

Ask which bots, AI crawlers and search engines visit your site, what they fetch, where they are refused, and how that lines up with your traffic. Salience works from your server logs, so cached pages and static files are counted too.

Sign-in uses Salience OAuth. There is no API key to copy or configure.

## Requirements

A Salience account with at least one website sending logs. Setup help is in the [Salience help pages](https://salience.com/help/).

## Cursor

Manifest: [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json), with the MCP server in [`mcp.json`](mcp.json).

1. Open **Cursor Settings**, go to the plugins or MCP section, and add Salience Logs once it is listed.
2. When Cursor asks you to sign in to Salience, approve access in the browser.

To connect the server by hand instead, add this to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "salience": {
      "url": "https://mcp-logs.salience.com/mcp"
    }
  }
}
```

## Gemini CLI

Manifest: [`gemini-extension.json`](gemini-extension.json), at the root of this repository.

Install the extension:

```bash
gemini extensions install https://github.com/salience-technologies-limited/salience-mcp-plugins
```

Restart Gemini CLI after installing. The first time Gemini CLI connects to Salience it asks you to sign in. Run `/mcp auth salience-logs` if you need to sign in again.

## Claude

Manifest: [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json), with the MCP server in [`.mcp.json`](.mcp.json).

Salience Logs adds three skills that show Claude how to investigate crawler and bot activity:

- [`salience-ai-crawler-check`](skills/salience-ai-crawler-check/SKILL.md): which AI crawlers, assistants and agents visited, and what they fetched.
- [`salience-bot-access-check`](skills/salience-bot-access-check/SKILL.md): whether bots are served, challenged or blocked, and where.
- [`salience-weekly-crawler-summary`](skills/salience-weekly-crawler-summary/SKILL.md): a short weekly summary of crawler and bot activity.

The plugin runs no code of its own. Once you connect and sign in, Claude sends your questions' tool requests to the Salience MCP server and reads the results from your Salience account. The plugin stores nothing on your computer. How Salience handles data is set out in the [privacy policy](https://salience.com/privacy/).

## Antigravity

Manifest: [`.antigravity-plugin/plugin.json`](.antigravity-plugin/plugin.json), with the MCP server in [`mcp_config.json`](mcp_config.json).

When the plugin connects to Salience, sign in to Salience in the browser and approve access.

## What you can ask

- Which AI crawlers visited my site this week?
- Are any search engine bots being blocked or challenged?
- Are AI assistants getting past the homepage?
- Which sitemap URLs are not being crawled?
- Summarise crawler activity for the last 7 days.

Tool details are in the [Salience MCP docs](https://salience.com/llms/mcp.md).

## Links

- Website: https://salience.com
- MCP docs: https://salience.com/llms/mcp.md
- Privacy policy: https://salience.com/privacy/
- Terms: https://salience.com/terms/
- Support: https://salience.com/contact/

## Licence

[MIT](LICENSE). Copyright (c) 2026 Salience Technologies Ltd.
