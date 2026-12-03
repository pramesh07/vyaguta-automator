# Vyaguta API reference (fill in, then keep in sync)

Base URL: https://vyaguta.lftechnology.com
Discovered 2026-10-16 from the attendance app bundle (`/attendance/assets/index-*.js`) and live GETs.

API bases (from the bundle's env config):
- Leave/attendance/worklogs: `https://vyaguta.lftechnology.com/api/leave`
- Core (user, holidays, projects): `https://vyaguta.lftechnology.com/api/core`
- Teams (involvements, allocations): `https://vyaguta.lftechnology.com/api/teams`
- Auth: `https://vyaguta.lftechnology.com/api/auth`

## Known UI pages
- Attendance: https://vyaguta.lftechnology.com/attendance
- Worklog for one day: https://vyaguta.lftechnology.com/attendance/worklogs/<worklogId>
  (the number is a **per-day worklog record ID**, not the employee ID)

## Browser tools
The skills drive Claude's own browser. No Playwright, Node.js or separate MCP server is needed.
- **Built-in browser** (Claude desktop app, tools `mcp__Claude_Browser__*`): use this when it's available.
  Its sign-ins persist between sessions, so the user logs in to Vyaguta once.
- **Claude in Chrome** (tools `mcp__claude-in-chrome__*`, e.g. Claude Code CLI started with `--chrome`):
  use it only when the built-in browser isn't in the session. Start with `tabs_context_mcp` and work in a
  tab you created (`tabs_create_mcp`).
- If neither is available, tell the user and stop (or use `VYAGUTA_TOKEN` with curl if it is set).

| Need | Built-in browser | Claude in Chrome |
|---|---|---|
| Open a page (opens the pane if needed) | `navigate` | `navigate` |
| Run `fetch` in the page (API calls) | `javascript_tool` | `javascript_tool` |
| Read the page / check login | `get_page_text`, `read_page` | `get_page_text`, `read_page` |
| List tabs | `tabs_context` | `tabs_context_mcp` |
| Network calls / console (discovery only) | `read_network_requests`, `read_console_messages` | `read_network_requests`, `read_console_messages` |

- `javascript_tool` evaluates code with REPL semantics: top-level `await` works and the **last expression
  is the result**. Write an async IIFE and end with it, e.g.
  `(async () => { const r = await fetch('/api/core/me/info?types=user', {headers:{Authorization:'Bearer '+tok}}); return {status:r.status, id:(await r.json()).data.user.id}; })()`.
  Return only the fields you need (never tokens), and keep results small.
- The page must be on `https://vyaguta.lftechnology.com` (same origin) before calling `fetch`. If it shows the
  Google sign-in page instead, ask the user to sign in there and say when it's done. Never type credentials.
- To wait, `await new Promise(r => setTimeout(r, 2000))` inside the script, or re-check with `get_page_text`.
- If a site needs the user's approval in the pane, let them approve it. Don't retry a declined site.

## Auth
- Header: `Authorization: Bearer <accessToken>` (confirmed: curl with `$VYAGUTA_TOKEN` gets 200).
- In the browser the app keeps tokens in **cookies** `accessToken` and `refreshToken` (path `/`).
  So in browser mode, read with `document.cookie` (cookie `accessToken`) inside `javascript_tool`. Never print it.
- The access token is a JWT with a **short lifetime (~15-20 min)**, claims `data, exp, iat`.
  Check `exp` before a batch of writes. On 401 the app refreshes with
  `POST /api/auth/token` body `{ "refreshToken": "<refreshToken>", "clientId": "lms" }` → `{ accessToken }`.
  **User preference:** when the token is expired (or about to be), refresh it this way instead of asking
  the user to log in again. Do it inside the page (`javascript_tool`), read `refreshToken` from the cookie,
  and write the new `accessToken` (and `refreshToken` if returned) back to the cookies (path `/`) so the app's
  session stays valid. Never return the token values from the evaluate call.
- Not logged in → app redirects to Google SSO (`/api/auth/google-callback`).

## Data model (important)
Vyaguta creates **one worklog record per working day** when you check in / apply attendance
(`location` HOME/OFFICE). Until tasks are filled, the record has `status: "PENDING"` and `worklog: null`.
"Filling a worklog" = **PUT the tasks onto that day's existing record**. It is not a POST.
- `worklog` = array of involvements, each with tasks; `duration` is in **minutes** (8h = 480).
- Statuses: `PENDING` (empty or draft), `SUBMITTED`, `APPROVED`, `REJECTED`, `CANCELLED`.
- A day's hours = sum of `tasks[].duration` across all involvements / 60.

## Endpoints
| Purpose | Method + path | Notes |
|---|---|---|
| Per-day state for range (worklog record, leave, holiday, weekend) | `GET /api/leave/calendar?fetchType=self&startDate=YYYY-MM-DD&endDate=YYYY-MM-DD&worklog=true&size=62` | Paginated (default `size=10`, `page=1`). Pass `size` ≥ days in range. Returns `{data:[day], meta:{total,page,size}}`. |
| Worklog detail (tasks) | `GET /api/leave/worklogs/:worklogId` | `{data:{id, workDate, status, worklog:[...]|null, location, workshift, allocations, ...}}` |
| Fill / submit tasks for a day | `PUT /api/leave/worklogs/:worklogId` | Same call for "save draft" (`status:"PENDING"`) and "submit" (`status:"SUBMITTED"`). Body below. |
| Apply attendance (create day record) | `POST /api/leave/worklogs` | Only when a weekday has **no** record. Body not captured yet (roster-style `{workDate, location, workShift}`). TODO before using. |
| Holidays | `GET /api/core/holidays?startDate=&endDate=` | List has `countries`. Filter to `Nepal`. The calendar endpoint already includes `holiday` per day. |
| Leaves | `GET /api/leave/leaves?fetchType=self&startDate=&endDate=` | The calendar endpoint already includes `leave` per day. |
| Involvements (projects/areas you can log to) | `GET /api/leave/worklogs/involvements` | `{data:[{id, name, type:"Project", status}]}` |
| Task types | `GET /api/leave/task-types` | `{data:[{id, name}]}`. Exclude `Personal Time Off` (17); the app does too. |
| Current user | `GET /api/core/me/info?types=user` | `data.user.id` = user ID (worklog `userId`), `data.user.empId` = employee number. |

### Calendar day row (trimmed)
```json
{ "date": "2026-10-12", "isWeekend": 0,
  "worklog": { "id": 595277, "status": "PENDING", "worklog": null, "location": "HOME", "workShift": null },
  "leave": null,
  "holiday": null,
  "remoteApplication": null }
```
- Weekends come back with `isWeekend: 1` and a placeholder `holiday` (`name: null`). Use `isWeekend`.
- `leave` example: `{ "id": 63064, "status": "APPROVED", "leaveType": "Leave Without Pay", "isAutomated": 1, ... }`.
  `isAutomated: 1` = system-applied leave (e.g. auto-LWP), not one the user applied for.
- `calendar.worklog.worklog` is always null here. Fetch `GET /worklogs/:id` to get existing hours.

### PUT body (from the app's submit handler)
```json
{
  "worklog": [
    { "involvement": { "id": <involvementId>, "name": "<project name>", "type": "Project" },
      "tasks": [
        { "taskType": { "id": 4, "name": "Meeting" }, "note": "- attended team sync up", "duration": 30, "isRecurring": false },
        { "taskType": { "id": 1, "name": "Coding" }, "note": "- working on ...", "duration": 450, "isRecurring": false }
      ] }
  ],
  "status": "SUBMITTED",
  "workshift": "DAY_SHIFT",
  "morale": { "moodId": null, "categoryIds": [], "comment": "" }
}
```
- PUT **replaces** the record's whole `worklog` array. For a partly filled day, send the existing
  tasks unchanged plus the new ones, or skip the day. Never drop existing tasks.
- `morale` is **required on morale days** (Fridays in cycle weeks 2 and 4, e.g. 2026-10-09). The server
  rejects without it: `400 "Employee morale data is mandatory on <date>"`. Always ask the user for their mood.
  Never pick one for them.
  - Moods: `GET /api/leave/employee-morale/moods` → Awesome 1, Pleasant 2, Neutral 3 (hidden in UI), Sad 4, Awful 5.
  - Categories: `GET /api/leave/employee-morale/categories` → Career Growth 1, Worklife Balance 2,
    Mental Wellbeing 3, Physical Wellbeing 4, Others 5. At least one is required when the mood is Sad or Awful.
  - Body: `"morale": { "moodId": 2, "categoryIds": [], "comment": "" }`.

### Locking (client-side rule `Jo`, server likely enforces too)
- Current week: editable.
- Previous week: editable until **Tuesday 12:00 PM** (user's timezone), then locked.
- Older: locked unless a worklog unfreeze request is approved
  (`/api/leave/worklog-unfreeze-requests`). Don't create those automatically.

## Defaults (same for everyone)
- Task: `Coding` (id 1) for non-meeting time. `Meeting` (id 4) for calendar events.
  Other common types: `Research` (13), `Others` (10). Confirm IDs with `GET /api/leave/task-types`.
- Daily hours: 8 (hard maximum per day, across all entries) = 480 minutes.
- Exclusions (title keywords): lunch, OOO, focus.

Per-user settings (project, fallback note, extra exclusions) are **not** stored here. They live in
the user's config file. See "User config" below.

## User config
Path: `~/.config/vyaguta/config.json`. It is outside the plugin, so plugin updates don't touch it.
```json
{
  "involvement": { "id": 0, "name": "<project name>", "type": "Project" },
  "fallbackNote": "- working on <project> tasks",
  "extraExclusions": []
}
```
- **First run (file missing):** `GET /api/leave/worklogs/involvements`, show the active ones, and ask
  the user which project to log to and what fallback note to use. Write the file only after they confirm.
- **Every run:** re-check that `involvement.id` is still in `/worklogs/involvements` with an active status.
  If not, ask the user to pick again and update the file.
- `extraExclusions` adds title keywords to the default exclusions.

## API overrides
`discover-vyaguta-api` writes its findings to `~/.config/vyaguta/api-overrides.md`, not to this file
(this file is replaced on every plugin update). Every skill: if that file exists, read it after
this one. Where they disagree, the override wins.

## Mapping rules (calendar -> worklog)
- One task per accepted calendar event: taskType `Meeting`, duration = event minutes (rounded to 15),
  note = `- attended <event title>`.
- Remaining time up to 480 min → one `Coding` task with `fallbackNote` from the user config (the user can edit).
- If meetings exceed 480, trim the shortest / lowest-priority events first so the total is exactly 480.
- One PUT per day (all tasks for the day in one body), under the user config's `involvement`.

## Approvals (as leave issuer)
Discovered 2026-12-02 from the attendance bundle (`index-f5f9e1ce.js`) and live GETs. Used by the
`approve-worklogs` and `approve-leaves` skills. "Issuer" = the user's `leaveIssuer`; that person approves
both their leaves and their worklogs. Always compare against your own user ID from `/api/core/me/info`.

### Worklogs
| Purpose | Method + path | Notes |
|---|---|---|
| Reportees' day rows | `GET /api/leave/calendar?fetchType=team&startDate=&endDate=&worklog=true&size=1000` | One row per employee per day: `{date, employee:{id, empId, fullname}, worklog:{id, status}, leave, holiday, isWeekend, leaveIssuer:{id, fullname}}`. Keep only rows with `leaveIssuer.id === myId` and `worklog.status === "SUBMITTED"`. |
| Worklog detail | `GET /api/leave/worklogs/:id` | `data.worklog[].tasks[]` = `{taskType:{name}, note, duration(min), isRecurring}`, plus `user`, `leaveIssuerId`, `status`, `workDate`. |
| Approve / reject | `PATCH /api/leave/worklogs/:id/status` | **Confirmed 2026-12-02** (approve). Body `{"status":"APPROVED"}` or `{"status":"REJECTED","remarks":"<reason>"}`. The app allows it only when `status === "SUBMITTED"` and you are the leave issuer (or have the WORKLOG.UPDATE permission). |
| Counts | `GET /api/leave/attendance/summary?fetchType=team` | `data.worklog.submitted` = count waiting on you. Useful as a quick check. Statuses with a zero count are **left out** (e.g. `{pending:4, approved:951, cancelled:25}`), so a missing `submitted` means 0. |

### Leaves
| Purpose | Method + path | Notes |
|---|---|---|
| Leaves I issue | `GET /api/leave/leaves?fetchType=team&leaveIssuerIds=<myId>&status=REQUESTED&size=200` | **`leaveIssuerIds` is required.** Without it `fetchType=team` returns other issuers' leaves across the org. Also keep only `currentLeaveIssuerId === myId`. `fetchType=all` is HR-only (403). |
| Leave detail | `GET /api/leave/leaves/:id` | Includes the reason and full details. Fetch before showing a request to the user. |
| Approve / reject one | `PATCH /api/leave/leaves/:id` | Body `{"status":"APPROVED","remarks":"","isConverted":false}`. To reject: `{"status":"REJECTED","remarks":"<reason>","isConverted":false}`. |
| Bulk approve | `PATCH /api/leave/leaves/status` | Body `{"leaveIds":[..], "status":"APPROVED"}`. The app uses this only for approve. Prefer one-by-one so each result is reported. |
| Leave balance | `GET /api/leave/leave-balance?userId=<id>` (params unverified) | Optional context only. |

- Leave statuses: `REQUESTED` (pending), `APPROVED`, `REJECTED`, `CANCELLED`.
- Leave fields: `id, userId, empId, firstName, lastName, leaveType, startDate, endDate, leaveDays, leaveStatus,
  currentLeaveIssuerId, isAutomated, isConverted`.
- Rejection reasons offered by the app: `Project health concern`, `Code of conduct violation`, `Other` (free text).
