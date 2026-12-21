---
name: salience-bot-access-check
description: Find out whether search engine and AI bots are being served, challenged or blocked on a site. Use when the user asks why a bot cannot reach pages, whether a firewall or CDN is blocking crawlers, or about 403, 429 or challenge responses to bots.
---

# Bot access check

Uses the Salience connector. If it is not connected, ask the user to connect Salience and sign in.

1. Call `list_websites` and confirm the site.
2. Call `get_bot_access` for the period in question (default: the last 7 days).
3. For any bot with challenged or blocked requests, call `get_requests` filtered by that bot and by status to see the paths and status codes involved.
4. If the user names a path, filter `get_requests` by that path.
5. Call `get_status_codes` if the user wants the overall picture of errors.

Report:

- each bot with refused, challenged or blocked requests, with counts
- the paths and status codes involved
- whether the blocked bot is a verified search engine or AI crawler

Keep to what the logs show. Do not say a firewall rule is the cause unless the data shows it; suggest where the user can check instead.
















