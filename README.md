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

## Tools and permissions

The plugin connects to the hosted Salience MCP server at `https://mcp-logs.salience.com/mcp`. It runs no code of its own. The server's tools do not change your website, hosting or CDN settings.

When you sign in to Salience, you choose what the plugin may do. Access is read only by default. The tools that change something in your account only work if you tick "Allow changes" (read and write) on the Salience approval page, and you can disconnect the plugin at any time by revoking its key under Organisation, then API Access, in the Salience app.

### Read-only tools

75 of the server's 93 tools only read data from your Salience account and change nothing. They cover:

- your websites, setup status and billing status
- traffic, requests, paths, status codes, IP addresses, referrers, devices and countries
- search engine and AI crawler activity, bot access (served, challenged or blocked), robots.txt and sitemaps
- crawl results, URL details, segments, Search Console and Google Analytics figures where those sources are connected
- recommendations, insights, site health, site checks, fired alerts, alert settings and site events
- your saved exports and the definitions of Salience metrics

### Tools that change something in your Salience account

These 18 tools create, update or delete things in your Salience account. They need read and write access, except `create_export` and `create_seo_report`, which start background jobs and also work with read-only access:

| Tool | What it does |
|---|---|
| `create_export` | Creates a background export job that prepares a CSV download of your log data in Salience. |
| `create_seo_report` | Creates a Technical SEO Report for a website, saved to the site's downloads in Salience. |
| `acknowledge_alert` | Updates an alert to mark it as seen. |
| `add_site_event` | Adds a site event, such as a deploy or content change, to the site's timeline. |
| `import_crawl_stats` | Uploads a Search Console Crawl Stats export so Salience can compare it with your logs. |
| `suppress_bot` | Updates your alert settings so a bot stops raising SEO error alerts, optionally for a set number of days. |
| `unsuppress_bot` | Updates your alert settings to undo `suppress_bot`. |
| `resolve_recommendation` | Updates a recommendation to mark it as resolved so it stops showing. |
| `unresolve_recommendation` | Updates a resolved recommendation to reopen it. |
| `create_segment` | Creates a saved segment (a named group of pages). |
| `delete_segment` | Deletes a saved segment. |
| `add_site_context` | Adds a note that something on the site is by design. Alerts it covers are still recorded, but no alert email, webhook or digest line is sent for them. |
| `remove_site_context` | Deletes a site context entry. The note is not kept, and alerts it covered are delivered again. |
| `start_crawl` | Starts a Salience crawl of your site. |
| `cancel_crawl` | Cancels a running Salience crawl. |
| `create_website` | Adds a website to your Salience account and returns its log connection details. |
| `start_trial` | Starts the one 14-day trial of a paid plan for a Free organisation. Nothing is charged. |
| `start_checkout` | Returns a Stripe Checkout link to pay for a paid plan or add a card during a trial. Card details are entered on Stripe's own page, never in the chat. The plan updates once payment completes. |

In short, the server can create exports, reports, segments, site events and websites, update alerts, recommendations and alert settings, start and cancel crawls, delete saved segments and site context entries, start a trial, and start a payment through a Stripe Checkout link. It does not send emails or messages, publish content, or change who has access to your account.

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
