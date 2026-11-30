### 2f. Brand the page

Make a copy of `assets/daily-plan.html` (in this skill's folder) in your workspace. Change only these marked spots, using the values in their `my-design` skill. If they chose the default look, use the file as it is.

1. **Colors.** Find the comments `BRAND COLORS (light)` and `BRAND COLORS (dark)` (the dark one appears twice). Each is followed by a line setting `--accent` and `--accent-soft`.
   - Light `--accent`: their main brand color. It must reach a contrast ratio of 4.5:1 against white (#FFFFFF), because it's used for text on white and as a button with white text. Calculate it. If it falls short, darken the same hue until it passes, and tell them you did.
   - Light `--accent-soft`: a very pale tint of the same hue, close to white (for example 90% white).
   - Dark `--accent` (both places): a lighter version of the same hue that reaches 4.5:1 against #1A2029.
   - Dark `--accent-soft` (both places): a very dark version of the same hue, close to #1A2029.
2. **Fonts.** Only if they named fonts available on Google Fonts. Replace the Google Fonts link under the `BRAND FONT` comment with one that loads their fonts, and set `--font-body` and `--font-head` in the light `:root` block, keeping a fallback such as `-apple-system,"Segoe UI",sans-serif`. Otherwise leave the fonts alone.
3. **Full palette.** Only if their brand guide gives a page background, panel or card colour, text colours and border colour. Under the `BRAND BASE (light)` comment set `--ground` (page), `--panel` (cards), `--ink` (main text), `--ink-2` (secondary text), `--ink-3` (muted text), `--line` and `--line-2` (borders), and if the guide says so `--hair` (for example 0.5px hairlines), `--r` (corner radius, for example 4px), `--label` (section label colour, often their secondary colour), `--head-weight` (for example 700), `--font-mono` and `--label-font` (a mono font if they use one; load it in the same Google Fonts link). Check contrast: `--ink` and `--ink-2` reach 4.5:1 on `--ground` and `--panel`, `--label` reaches 4.5:1 on `--ground`; darken until they pass and say so. Leave the dark-mode blocks as they are apart from the accent.
4. **Logo.** Only if they uploaded one. Convert it to PNG at 80 pixels tall (keep the proportions) and keep it under 100 KB. Under the `BRAND LOGO` comment, set the image's `src` to a `data:image/png;base64,...` URI of that file and set `alt` to their organization's name. The page shows it when `src` is set.

Make these edits with a short script that reads the file and replaces the exact text, so nothing else in the file changes.

### 2g. Publish their page

Publish the branded copy as a new artifact. You know the email and calendar connectors from step 1: set `EMAIL_ACCOUNTS` (the accounts they chose, main account first, each with key, address, app and server), `EMAIL_APP` and `EMAIL_SERVER` (the main account's app and server), `CALENDAR_SERVER`, `GMAIL_LIVE` (true if any chosen account is Gmail) and `CALENDAR_LIVE` (true only if the calendar connector is Google Calendar) now.

- Title: `Daily Plan`
- Icon: `checklist`
- Capabilities: start from `{"db":{},"user":{}}` and add:
  - if `GMAIL_LIVE` is true: `"sample":{}`, and in `mcp.servers` one entry for each chosen Gmail account's server (once per server): `{"server":"<that server>","tools":["search_threads","label_thread","unlabel_thread","get_thread","get_draft","update_draft","create_draft"]}`
  - if `CALENDAR_LIVE` is true: in `mcp.servers` the entry `{"server":"<CALENDAR_SERVER>","tools":["list_events"]}`
  - if neither is true, leave out `mcp` and `sample`.
  For example, for Gmail and Google Calendar: `{"db":{},"user":{},"sample":{},"mcp":{"servers":[{"server":"Gmail","tools":["search_threads","label_thread","unlabel_thread","get_thread","get_draft","update_draft","create_draft"]},{"server":"Google_Calendar","tools":["list_events"]}]}}`. With a second Gmail account, add a second Gmail entry with its own server name and the same seven tools.
  The page can only use the servers listed here. That's why adding an email account later needs a short chat (see "Adding another email account later").

Note the artifact URL. Tell them it's their private Daily Plan, that their goals are already on it, and that the rest fills in after Part 3's first run. Write the link out as text in your message, so they can copy it, and ask them to keep it: they'll need it if they continue in a new Cowork task.

### 2h. Save their choices so far

Use the ArtifactData tool to write these documents to their new artifact. `me` in a path means them. Some values come from Part 3; until then use the defaults shown, and Part 3 updates them.

1. Collection `data/users/me`, doc `setup`: `{"gmailLive": <GMAIL_LIVE>, "calendarLive": <CALENDAR_LIVE>, "mailApp": "<EMAIL_APP>", "gmailServer": "<the main account's server if it is Gmail, else the first Gmail account's server, else "">", "calendarServer": "<CALENDAR_SERVER if Google Calendar, else "">", "accounts": [{"key": "<short key>", "address": "<address>", "app": "<Gmail, Outlook or the app's name>", "server": "<server name>", "live": <true only if this account is Gmail>, "primary": <true for the main account only>, "param": <null, or {"name": "<the account parameter's exact name>", "value": "<its value for this account>"} only if step 1 found one tool that picks between accounts>}, ...], "declinedAccounts": [<the server name, or server plus ":" plus the param value, of every account they chose not to include>], "parts": ["you", "look"]}`. List the main account first.
2. Collection `data/users/me`, doc `state`: `{"planDate": "", "plan": [], "projects": [<their project names>], "agenda": []}`
3. Collection `data/users/me`, doc `settings`: `{"hidden": [<"goals" if they skipped goals, else nothing yet>]}`
4. Collection `data/users/me`, doc `mail`: `{"sweepDate": "", "fyiLabelId": "", "ownerEmail": "<their main email address>", "ownerEmails": [<every address in accounts>], "byAccount": {}}`. The morning run fills in each Gmail account's labels under `byAccount`.
5. Collection `data/users/me`, doc `notes`: `{"processed": []}`
6. Collection `data/users/me`, doc `profile`: `{"stakes": "<their answer to 2a>", "priorities": [{"id": "<short random id>", "name": "<name>", "rank": 1, "why": "<one line, or "">", "confirmedAt": "<today>"}, ...], "people": [], "prepFor": "", "chaseAfterDays": 3, "neverChase": [], "reviewCadence": "weekly", "reviewWeek": 0, "agentStyle": {"engage": "checkin", "depth": "thorough"}, "notNow": [{"id": "<short random id>", "name": "<their words>", "why": "<reason or "">"}, ...], "patterns": [{"id": "<short random id>", "text": "<their words>"}, ...], "numbers": [], "lookahead": [], "keep": [], "reviewCycle": {"kind": "<calendar, fiscal or dates>", "startMonth": <1 to 12, the month their financial year starts, or 1>, "dates": [<up to 4 "MM-DD" strings if kind is dates, else none>]}, "updatedAt": "<now>"}`. Rank the priorities in the order they gave.
6b. Collection `data/users/me`, doc `goals`: `{"formal": <true for OKRs, else false>, "period": "<for example 2027-Q1, or their words>", "objectives": [{"id": "<short random id>", "name": "<their words>", "why": "<or "">", "progress": "", "status": "", "signal": "<how they'll know, if it has no key results, or "">", "krs": [{"id": "<short random id>", "text": "<their words>", "target": "<or "">", "baseline": "<or "">", "signal": "<how they'll know it moved, or "">", "progress": "", "status": ""}, ...]}, ...], "updatedAt": "<now>"}`. Use `"objectives": []` if they skipped goals. Never pre-fill progress or status: those are theirs to set. Don't create anything in `data/users/me/goals/log`.
7. Collection `data/users/me`, doc `summary`: `{"asOf": "", "text": "", "commitments": [], "watch": []}`
8. Collection `data/users/me`, doc `runlog`: `{"days": []}`
9. Collection `data/users/me`, doc `teach`: `{"created": "<today>"}` (the page keeps their "Teach it" rules under it).
10. Collection `data/users/me`, doc `voice`: `{"approved": [], "proposal": null, "skillText": "<the full text of my-voice (or their older voice skill), without the frontmatter, or "" if none>"}`
