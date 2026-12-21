---
name: salience-ai-crawler-check
description: Check which AI crawlers, AI assistants and AI agents visited a site and what they fetched. Use when the user asks about AI crawlers, ChatGPT, Claude, Perplexity or Google AI visits, AI visibility, or whether AI systems can reach their pages.
---

# AI crawler check

Uses the Salience connector. If it is not connected, ask the user to connect Salience and sign in.

1. Call `list_websites` and confirm which site the user means. If there is only one, use it.
2. Call `get_bots` for the period the user asked about (default: the last 7 days) and pick out the AI crawlers.
3. Call `get_ai_agents` to see AI assistants and agents that fetch pages for a user, and how far into the site they get.
4. Call `get_bot_access` to see whether those requests were served, challenged or blocked.
5. If the user asks what the crawlers were doing, call `get_crawl_purpose`.

Report:

- which AI crawlers, assistants and agents visited, with request counts
- whether they were served, challenged or blocked, and on which paths if that is clear
- anything that changed compared with the previous period, if the data shows it

Say which period the figures cover. If a tool returns no data, say so and suggest checking that the site is sending logs, rather than guessing.
















