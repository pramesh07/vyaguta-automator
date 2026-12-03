# vyaguta — Claude Code plugin

Fill your [Vyaguta](https://vyaguta.lftechnology.com) worklogs from Google Calendar, and review/approve
your reportees' worklogs and leave requests, from inside Claude Code.

| Command | What it does |
|---|---|
| `/vyaguta:fill-worklog [from] [to]` | Finds days with missing worklog hours, proposes tasks from your Google Calendar, and submits them **after you approve the list**. Default range: 1st of this month → today. |
| `/vyaguta:approve-worklogs [from] [to]` | Lists your reportees' submitted worklogs with flags (≠8h, empty notes, on leave), then approves/rejects the ones you pick. Default: last 30 days. |
| `/vyaguta:approve-leaves [employee]` | Lists pending leave requests you issue, with flags (overlap, past, long), then approves/rejects the ones you pick. |
| `/vyaguta:discover-vyaguta-api` | Maintenance: re-captures Vyaguta's API from the web app when an endpoint breaks. |

You don't have to type the commands. Asking "fill my worklogs for this week" or "any pending leaves?" works too.

## Requirements

- **Claude's own browser**, no extra install. In the Claude desktop app (Code tab) the skills use the
  built-in browser pane. In the Claude Code CLI, use Claude in Chrome (start with `claude --chrome`).
- **Google Calendar connector** (only for `fill-worklog`): connect it in claude.ai → Settings → Connectors,
  or run `/mcp` in Claude Code.
- An LF Vyaguta account. The approve commands only show people you are the leave issuer for.

## Install

```text
/plugin marketplace add <this-repo-url>
/plugin install vyaguta@vyaguta-tools
```

Restart Claude Code if the commands don't show up.

To try a local checkout without installing: `claude --plugin-dir /path/to/vayguta-automator`.

## First run

1. **Log in.** The first command opens Vyaguta in Claude's browser (the built-in pane, or a Chrome tab with
   Claude in Chrome). Approve the site if asked, then sign in with Google there. The browser remembers the
   session, and the access token refreshes automatically.
   Claude never sees or stores your password, and never prints or saves tokens.
2. **Pick your project** (`fill-worklog` only). It lists your active Vyaguta projects, asks which one to log
   to and what the default note should be, then saves your answer to `~/.config/vyaguta/config.json`:
   ```json
   {
     "involvement": { "id": 123, "name": "My Project", "type": "Project" },
     "fallbackNote": "- working on My Project tasks",
     "extraExclusions": ["standup-optional"]
   }
   ```
   Edit or delete that file any time. Deleting it repeats the setup.

## Safety

- **Nothing is written without your OK.** Every command shows the exact list first (a dry run) and only
  submits, approves or rejects the rows you confirm.
- `fill-worklog` never removes or changes existing tasks, never goes above 8h a day, only writes to days that
  are still `PENDING`, and skips locked weeks. On morale days it asks for your mood and never picks one.
- Rejections always ask you for the reason. The plugin never makes one up.
- The approve commands only touch records where **you** are the leave issuer.
- The skills pre-approve the read-only browser tools they need plus `javascript_tool` (`allowed-tools`), so
  you won't be prompted for each call. `javascript_tool` sends the API calls, so the confirmation step in each
  command is the safeguard. Clicks and typing are not pre-approved.

## Optional: token instead of browser

If you set `VYAGUTA_TOKEN` (the `accessToken` cookie from a logged-in Vyaguta tab), the skills call the API with
`curl` instead of the browser. The token expires in about 15–20 minutes, so the browser login is usually easier.

## Troubleshooting

- **"No browser available"**: in the CLI, restart with `claude --chrome` (needs the Claude in Chrome
  extension), or use the desktop app's Code tab. Setting `VYAGUTA_TOKEN` also works without a browser.
- **An API call returns 404 or the wrong shape**: Vyaguta changed. Run `/vyaguta:discover-vyaguta-api`.
  It writes its findings to `~/.config/vyaguta/api-overrides.md`, which takes priority over the bundled
  reference. Please send the changes back to this repo (see below).

## Files

```
.claude-plugin/plugin.json        plugin manifest (bump "version" on every release)
.claude-plugin/marketplace.json   lets people install from this repo
skills/fill-worklog/api.md        Vyaguta API reference shared by all skills
skills/*/SKILL.md                 one folder per command
```

User files, outside the plugin (plugin updates don't touch them):
`~/.config/vyaguta/config.json`, `~/.config/vyaguta/api-overrides.md`.

## Contributing

Update `skills/fill-worklog/api.md` when Vyaguta's API changes (copy the relevant parts from your
`api-overrides.md`). Never commit tokens, cookies, or real employee names/IDs. Bump `version` in
`.claude-plugin/plugin.json` so installed copies pick up the change.
