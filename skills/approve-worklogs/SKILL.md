---
name: approve-worklogs
description: Review and approve (or reject) the submitted Vyaguta worklogs of employees the user is leave issuer for. Use when the user asks to approve, review, or check pending/submitted worklogs of their team or reportees.
argument-hint: "[from] [to]  (YYYY-MM-DD, default: 30 days ago .. today)"
allowed-tools: Read(~/.config/vyaguta/**), mcp__plugin_vyaguta_playwright__browser_navigate, mcp__plugin_vyaguta_playwright__browser_snapshot, mcp__plugin_vyaguta_playwright__browser_evaluate, mcp__plugin_vyaguta_playwright__browser_wait_for, mcp__plugin_vyaguta_playwright__browser_tabs, mcp__playwright__browser_navigate, mcp__playwright__browser_snapshot, mcp__playwright__browser_evaluate, mcp__playwright__browser_wait_for, mcp__playwright__browser_tabs
---

# Approve reportees' Vyaguta worklogs

Platform: https://vyaguta.lftechnology.com
API details: the **"Approvals (as leave issuer)"** and **"Auth"** sections of
[../fill-worklog/api.md](../fill-worklog/api.md). Read them first. Never guess endpoints. If a call
fails with 404, or the response shape doesn't match, run the `discover-vyaguta-api` skill.
If `~/.config/vyaguta/api-overrides.md` exists, read it too. Where it disagrees with api.md, it wins.

## Rules
- Auth works as it does in fill-worklog: use `$VYAGUTA_TOKEN` with curl if it is set. Otherwise make
  in-page `fetch` calls with `browser_evaluate`, reading the `accessToken` cookie and refreshing it as
  api.md describes. Never print, return, or write a token.
- Only act on worklogs where **you are the leave issuer** (`leaveIssuer.id` = your user ID) and
  `status === "SUBMITTED"`. Skip everything else, even if the API would accept it.
- Never approve or reject anything until the user has approved the exact list. Always list first.
- Rejecting requires a remark. Ask the user for it. Never make one up.
- Never edit a worklog's tasks. This skill only changes status.

## Workflow
1. **Who am I**: `GET /api/core/me/info?types=user` → `myId = data.user.id`.
2. **Range**: from `$ARGUMENTS`, else 30 days ago through today.
3. **Pending list**: `GET /api/leave/calendar?fetchType=team&...&worklog=true&size=1000`. Keep the rows
   with `leaveIssuer.id === myId && worklog.status === "SUBMITTED"`. Cross-check the count against
   `GET /api/leave/attendance/summary?fetchType=team` (`data.worklog.submitted`). The summary leaves out
   statuses with a zero count, so a missing `submitted` key means 0. Treat it as 0; don't skip the check.
   If the counts differ, widen the range (e.g. back 120 days) and say so.
4. **Details**: for each one, `GET /api/leave/worklogs/:id`. Compute total hours and collect the tasks.
5. **Show for review**: group by employee, one row per day:
   `employee | date | total h | tasks (type: duration, note)` plus flags:
   - `≠8h` when the total isn't 8h (under or over),
   - `empty notes` when a task has no note or a placeholder note,
   - `on leave` when the same day also has a leave or holiday.
   Then ask: approve all, approve all except flagged, or choose individual rows. For rejections,
   ask for the remark.
6. **Apply**: send one `PATCH /api/leave/worklogs/:id/status` per approved or rejected row
   (`{"status":"APPROVED"}` or `{"status":"REJECTED","remarks":"..."}`). In browser mode, run the
   whole batch in one `browser_evaluate` and return only `{id, httpStatus, message}` per row.
   Check the token's `exp` first and refresh it if needed.
   If `browser_evaluate` fails with "Execution context was destroyed" (the app reloaded the page),
   don't re-send anything blindly. GET each worklog first and retry only the ones still `SUBMITTED`.
7. **Report**: successes and failures per row, then re-fetch and confirm nothing approved is still `SUBMITTED`.
