---
name: discover-vyaguta-api
description: Explore the Vyaguta platform in a browser, capture the network calls behind worklogs, leaves and holidays, and record them in the fill-worklog skill's api.md. Use when api.md has TODOs, or when Vyaguta's API seems to have changed.
allowed-tools: Read(~/.config/vyaguta/**), Write(~/.config/vyaguta/**), Edit(~/.config/vyaguta/**), mcp__plugin_vyaguta_playwright__browser_navigate, mcp__plugin_vyaguta_playwright__browser_navigate_back, mcp__plugin_vyaguta_playwright__browser_snapshot, mcp__plugin_vyaguta_playwright__browser_take_screenshot, mcp__plugin_vyaguta_playwright__browser_evaluate, mcp__plugin_vyaguta_playwright__browser_network_request, mcp__plugin_vyaguta_playwright__browser_network_requests, mcp__plugin_vyaguta_playwright__browser_console_messages, mcp__plugin_vyaguta_playwright__browser_wait_for, mcp__plugin_vyaguta_playwright__browser_tabs, mcp__playwright__browser_navigate, mcp__playwright__browser_navigate_back, mcp__playwright__browser_snapshot, mcp__playwright__browser_take_screenshot, mcp__playwright__browser_evaluate, mcp__playwright__browser_network_request, mcp__playwright__browser_network_requests, mcp__playwright__browser_console_messages, mcp__playwright__browser_wait_for, mcp__playwright__browser_tabs
---

# Discover the Vyaguta worklog API

Goal: record real endpoints, auth format and payloads, captured from the app's own network traffic,
in `~/.config/vyaguta/api-overrides.md`. Do **not** edit the plugin's
[../fill-worklog/api.md](../fill-worklog/api.md): it lives in the plugin cache and is replaced on every
update. The other skills read the overrides file after api.md, and the override wins. Uses the Playwright MCP browser tools (`browser_*`).

## Rules
- Login: open https://vyaguta.lftechnology.com/attendance in the browser and let the user sign in
  themselves (Google SSO). Do not ask for their password. The browser profile keeps the session.
- If the user gave a token instead, read it from env var `VYAGUTA_TOKEN`. Never print it.
- Never write a token, cookie, or other secret value into any file or into chat.
  Record only the auth *format* (e.g. `Authorization: Bearer <token>`) and where the app keeps it
  (localStorage key, cookie name).
- Read-only exploration: do not submit, edit or delete anything. To learn the "create worklog"
  request, open the create form and read the request the form would send (from the app's JS
  bundle or the form fields). Only submit one if the user explicitly says so, for a day they choose.

## Steps
1. Navigate to the attendance page and wait for the user to confirm they are logged in.
2. Visit the worklogs page listed under "Known UI pages" in api.md, change the date range or
   month once, and open the leave and holiday views if they exist. Check whether the ID in the
   worklogs URL is the user's employee ID and which API calls use it.
3. After each view, list network requests (`browser_network_requests`). Keep the XHR/fetch calls
   to the API host; ignore static assets and analytics.
4. For each relevant call, record: method, full path, query params, auth header format, and a
   trimmed response example (2-3 items, personal data replaced with placeholders).
   Use `browser_evaluate` with `fetch` inside the page to re-run a GET when you need the body.
5. Find where the access token lives (localStorage/sessionStorage key or cookie) and whether the
   API accepts it as a bearer header. Note the token lifetime if visible (e.g. JWT `exp`).
6. Find the projects/tasks lookup endpoint if creating a worklog needs project or task IDs.
7. Write the findings to `~/.config/vyaguta/api-overrides.md` (create the folder if needed). Use the
   same section names as api.md, add only what is new or different, and start each section with the
   date it was discovered. Keep entries from earlier runs unless the new finding replaces them.
   Never write personal data (names, IDs, emails) or tokens there.
8. Show the user a summary of what changed and anything still unknown. Suggest they upstream it:
   copy the changes into the plugin repo's `skills/fill-worklog/api.md` and release a new version,
   so teammates get them too.
