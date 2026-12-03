---
name: approve-leaves
description: Review and approve (or reject) pending Vyaguta leave requests of employees the user is leave issuer for. Use when the user asks to approve, review, or check pending leave requests of their team or reportees.
argument-hint: "[employee name]  (optional; default: all pending requests)"
allowed-tools: Read(~/.config/vyaguta/**), mcp__Claude_Browser__tabs_context, mcp__Claude_Browser__navigate, mcp__Claude_Browser__javascript_tool, mcp__Claude_Browser__get_page_text, mcp__Claude_Browser__read_page, mcp__claude-in-chrome__tabs_context_mcp, mcp__claude-in-chrome__tabs_create_mcp, mcp__claude-in-chrome__navigate, mcp__claude-in-chrome__javascript_tool, mcp__claude-in-chrome__get_page_text, mcp__claude-in-chrome__read_page
---

# Approve reportees' Vyaguta leave requests

Platform: https://vyaguta.lftechnology.com
API details: the **"Approvals (as leave issuer)"** and **"Auth"** sections of
[../fill-worklog/api.md](../fill-worklog/api.md). Read them first. Never guess endpoints. If a call
fails with 404, or the response shape doesn't match, run the `discover-vyaguta-api` skill.
If `~/.config/vyaguta/api-overrides.md` exists, read it too. Where it disagrees with api.md, it wins.

## Rules
- Auth works as it does in fill-worklog: use `$VYAGUTA_TOKEN` with curl if it is set. Otherwise make
  in-page `fetch` calls with `javascript_tool` in Claude's own browser ("Browser tools" in api.md),
  reading the `accessToken` cookie and refreshing it as api.md describes. Never print, return, or write a token.
- Always pass `leaveIssuerIds=<myId>` when listing. Without it the API returns leaves from the whole
  org. Also drop any row whose `currentLeaveIssuerId !== myId`.
- Only act on `leaveStatus === "REQUESTED"`. Never touch APPROVED, REJECTED, or CANCELLED leaves.
- Never approve or reject anything until the user has approved the exact list. Always list first.
- Rejecting requires a reason (`Project health concern`, `Code of conduct violation`, or `Other`
  with text). Ask the user. Never make one up.
- Never set `isConverted: true`. Converting to another leave type is the user's call in the UI.

## Workflow
1. **Who am I**: `GET /api/core/me/info?types=user` → `myId = data.user.id`.
2. **Pending list**: `GET /api/leave/leaves?fetchType=team&leaveIssuerIds=<myId>&status=REQUESTED&size=200`,
   then filter as the rules say. If `$ARGUMENTS` names an employee, keep only that person's requests
   (case-insensitive match on first or last name). If the list is empty, say so and stop.
3. **Details**: for each one, `GET /api/leave/leaves/:id` to get the reason. For extra context,
   check the team calendar (`GET /api/leave/calendar?fetchType=team&startDate=&endDate=`) for other
   reportees already on leave on the same dates.
4. **Show for review**: one row per request:
   `employee | leave type | start → end | days | reason | applied on` plus flags:
   - `overlap` when another reportee is already on leave on any of those days,
   - `past` when the start date has already passed,
   - `long` when the leave is 5 days or more.
   Then ask: approve all, approve all except flagged, or choose individual rows. For rejections,
   ask for the reason.
5. **Apply**: send one `PATCH /api/leave/leaves/:id` per row,
   `{"status":"APPROVED","remarks":"","isConverted":false}` or
   `{"status":"REJECTED","remarks":"<reason>","isConverted":false}`. In browser mode, run the whole
   batch in one `javascript_tool` call and return only `{id, httpStatus, message}` per row. Check the
   token's `exp` first and refresh it if needed.
6. **Report**: successes and failures per row, then re-fetch and confirm nothing approved is still `REQUESTED`.
