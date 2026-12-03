---
name: fill-worklog
description: Fill missing Vyaguta worklogs using Google Calendar events as the source. Use when the user asks to fill, sync, or check missing worklogs/attendance for a date or range.
argument-hint: "[from] [to]  (YYYY-MM-DD, default: 1st of this month .. today)"
allowed-tools: Read(~/.config/vyaguta/**), Write(~/.config/vyaguta/**), Edit(~/.config/vyaguta/**), mcp__Claude_Browser__tabs_context, mcp__Claude_Browser__navigate, mcp__Claude_Browser__javascript_tool, mcp__Claude_Browser__get_page_text, mcp__Claude_Browser__read_page, mcp__claude-in-chrome__tabs_context_mcp, mcp__claude-in-chrome__tabs_create_mcp, mcp__claude-in-chrome__navigate, mcp__claude-in-chrome__javascript_tool, mcp__claude-in-chrome__get_page_text, mcp__claude-in-chrome__read_page
---

# Fill missing Vyaguta worklogs

Platform: https://vyaguta.lftechnology.com
API details (endpoints, auth, payloads, defaults): see [api.md](api.md). Read it first, then
`~/.config/vyaguta/api-overrides.md` if it exists (overrides win). If any endpoint is still marked TODO,
run the `discover-vyaguta-api` skill first. Never guess endpoints.
Per-user settings (project, fallback note): `~/.config/vyaguta/config.json`, described under
"User config" in api.md.

## Rules
- Auth, in this order:
  1. If env var `VYAGUTA_TOKEN` is set, use it only inside `curl` calls,
     e.g. `-H "Authorization: Bearer $VYAGUTA_TOKEN"`.
  2. Otherwise use the logged-in session in Claude's own browser (see "Browser tools" in api.md:
     the built-in browser, else Claude in Chrome). Open Vyaguta with `navigate` and make the API calls
     with `javascript_tool` running `fetch` inside the page, reading the token from where api.md says
     the app keeps it. If not logged in, ask the user to log in there.
  Never print, echo, return, or write the token into files, in either mode.
- Never create a worklog before the user has approved the exact list. Dry-run first, always.
- Never remove or change existing tasks. A PUT **replaces the day's whole task list**, so every
  PUT body must contain all existing tasks unchanged, plus the new ones.
- Only write to days whose record is `PENDING`. Skip `SUBMITTED`, `APPROVED`, `REJECTED` and
  `CANCELLED` days, and days locked by the rules in api.md ("Locking").
- A day's total worklog hours (existing + new) must never exceed 8. If calendar events add up to
  more, trim the lowest-priority or shortest events, or scale hours down, so the total is 8.

## Workflow
1. **Config**: load `~/.config/vyaguta/config.json`. If it's missing, run the first-run setup in
   api.md ("User config") before doing anything else. Check that the involvement is still active.
2. **Range**: from `$ARGUMENTS`, else the 1st of the current month through today.
3. **Existing state**: `GET /api/leave/calendar?fetchType=self&...&worklog=true` for the range, then
   `GET /api/leave/worklogs/:id` for each day with a record, and keep its existing `worklog` array.
   Missing day = weekday, not a holiday, not on leave, and fewer than 8 worklog hours.
   For a partly filled day, only propose the remaining hours (8 minus existing), flagged "partial".
4. **Calendar source**: use the Google Calendar MCP tools (if only `authenticate` tools exist,
   run authentication and ask the user to complete it). List events for each missing day.
   Ignore: declined events, all-day/out-of-office/focus-block entries, cancelled events, and
   anything matching the exclusions in api.md or `extraExclusions` in the user config.
5. **Map to entries**, following the mapping rules in api.md (project, task, hours, description).
   Days with no usable events: propose one `Coding` task with the config's `fallbackNote`,
   flagged "no calendar data" so the user can skip or edit.
   Morale days (see api.md): flag them and ask the user for their mood. Never pick one.
6. **Dry run**: show a table: date | project/task | hours | description | source (calendar/default).
   Ask the user to approve, edit rows, or skip days.
7. **Submit** approved days only: **one `PUT /api/leave/worklogs/:id` per day** (never POST),
   with the body format from api.md. Build `worklog` by merging: take the day's existing array
   from step 3, add the new tasks under the config's involvement (append to that involvement's
   `tasks` if it's already there, otherwise add a new involvement entry). Before sending, check
   that every existing task is still in the body and the day's total is ≤ 480 min. If either check
   fails, skip the day and report it.
8. **Report** per-day success/failure, then re-fetch the range and confirm nothing is still missing
   and no existing task was lost.
