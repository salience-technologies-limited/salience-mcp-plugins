---
name: salience-weekly-crawler-summary
description: Write a short weekly summary of crawler and bot activity on a site from Salience. Use when the user asks for a weekly report, a crawler summary, or what changed with bots and search engines this week.
---

# Weekly crawler summary

Uses the Salience connector. If it is not connected, ask the user to connect Salience and sign in.

1. Call `list_websites` and confirm the site.
2. Call `get_summary` for the last 7 days.
3. Call `get_seo` for crawler activity, and `get_bots` for the bot breakdown.
4. Call `get_ai_agents` for AI assistants and agents.
5. Call `get_alerts` for alerts fired in the same period.
6. If the user asks about search clicks, call `get_search_performance`. If Search Console is not connected, say so rather than estimating.

Write the summary in this order:

- one or two sentences on the week overall
- search engine crawlers: requests, and anything refused
- AI crawlers, assistants and agents
- alerts worth attention
- one or two suggested next checks, based only on what the data shows

State the dates covered. Keep numbers exactly as returned.



















