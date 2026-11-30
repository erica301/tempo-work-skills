### 3a. Write down the connections

From step 1, step 2 and the Part 3 topics in SKILL.md, settle these values. You'll use them in the scheduled tasks.

- `EMAIL_APP`: "Gmail", "Outlook", or the app's name, for the main account.
- `EMAIL_SERVER`: the main account's server name.
- `EMAILS`: every address they chose, main first, comma separated.
- `EMAIL_ACCOUNTS`: one line per account they chose, main first: `<key>: <address>, <app>, connector server "<server>"`, adding `, account parameter <name> = "<value>"` only if the account has one. For example `work: sam@northlight.org, Gmail, connector server "Gmail"`.
- `CALENDAR_SERVER`: the calendar connector's server name.
- `GMAIL_LIVE`: true if any chosen email account is Gmail.
- `CALENDAR_LIVE`: true only if the calendar connector is Google Calendar.
- `NOTES_SOURCES`: one line per meeting notes source they confirmed, saying how to find their notes. For Gemini notes: "Google Calendar events they were invited to (accepted or declined), attachments titled 'Notes by Gemini', read with Google Drive". For a notes app: "<server name>: meetings from the last 3 days where they were a participant". Or "none".
- `TASK_SOURCES`: one line per task tool they want pulled in, with the server name and which projects or lists to watch. Or "none".
- `CHAT_SOURCES`: one line per team chat tool they confirmed: "<server name>: direct messages to them and messages that @mention them; also channels <list, or none>". Or "none".

### 3b. Save the rest of their choices

Update their Daily Plan with what Part 3 added, using ArtifactData `update` so nothing from Part 2 is lost:
- doc `profile`: `people` (as `[{"id": "<short random id>", "name": "<name or organization>", "email": "<address if you know it, else "">", "expect": "<what they expect>", "tier": "first" or "wait"}, ...]`), `numbers` (as `[{"id": "<short random id>", "label": "<short label>", "how": "<how to count it and from which source>", "target": "<target or "">"}, ...]`), `prepFor` if they named meetings, and `updatedAt`.
- doc `settings`: `hidden` with any of "today", "week", "email" they turned off, plus "goals" if they skipped goals.
- doc `setup`: `parts` set to `["you", "look", "plan"]`.

### 3c. Set up the morning run and the weekly review

First list their scheduled tasks (`list_triggers`). If a "Daily Plan morning run" or "Daily Plan weekly review" already exists for another page, ask whether to replace it or give the new ones a different name, and wait for their answer. Then create two scheduled tasks with `create_trigger`. First the morning run:

- Name: `Daily Plan morning run`
- Cron: `CRON_TZ=<their IANA time zone, for example Europe/London> 20 4 * * *`, or the earlier time you agreed in interview topic 1.
- Initiation: `human_request`
- Prompt: the text in `references/morning-run-prompt.md` (the code block). Replace every `{{...}}` placeholder with their details. Where a value is "none", write "none". Paste their notes from interview topics 5 and 11 under "Their notes".

Then the weekly review:

- Name: `Daily Plan weekly review`
- Cron: `CRON_TZ=<their IANA time zone> <minute> <hour> * * <weekday>`, two hours before the review time they chose in topic 8, with the minute set to 20. For Friday at 2pm: `CRON_TZ=<zone> 20 12 * * 5`.
- Initiation: `human_request`
- Prompt: the text in `references/weekly-review-prompt.md` (the code block), with its `{{...}}` placeholders filled the same way.

Tell them each schedule appears as a **Schedule task** card, which may be folded under "Creating scheduled task": they open it, check it says **Cloud** and **Auto** (or, if SEND_GUARD is "declined", that it isn't set to Auto), then press **Schedule**. Wait until both are scheduled. Then check the approval setting in each result (`permission_mode`). If either isn't `auto`, tell them: "Open each Daily Plan scheduled task's settings and turn on Automatically approve. Otherwise they stop waiting for someone to click." Wait until they say it's done. If their organization doesn't allow it, tell them the run will need their approval each morning and carry on. If SEND_GUARD is "declined", don't ask them to turn on Automatically approve, and if either task already shows `auto`, ask them to turn it off and wait until they say it's done. Tell them: "Because the sending tools aren't blocked, your Daily Plan runs will wait for your approval each morning, so an email can't trick it into sending or deleting anything without you seeing it. When you've blocked those tools (Customize, then Connectors), tell Claude and turn on Automatically approve." An unattended run with sending or deleting tools unblocked is the one setup this Daily Plan doesn't allow.

### 3d. Test it once

1. Run the morning run now with `fire_trigger`. It shows a **Run task now** card for them to press. Don't run the weekly review: it needs a week of real use first. Tell them it takes a few minutes, and give them the scheduled task's name so they can open the run and watch. When they open their page and it says it uses connectors, they press **Continue**.
2. When it has finished, read their Daily Plan with ArtifactData:
   - doc `brief`: does `date` equal today?
   - collection `data/users/me/state/tasks`: how many tasks are there?
   - doc `mail`: does `sweepDate` equal today? Only if Email is on.
   - doc `brief`: does it have `suggestions`, and does each have a real `why`?
3. Tell them that on this first run there's no top pick yet: everything it found is a new task, and it only ranks tasks they've kept. Ask them to go through **New since yesterday** on the Morning brief now (Keep, Do today, This week, Already done or Not mine), and tomorrow's brief ranks them. If they kept some and the brief has suggestions, ask them to look at the top pick and ask: "Is the top pick right? Does anything look wrong or surprising?" If the top pick is wrong, ask why, and save their answer as a rule: a doc in collection `data/users/me/teach/rules` with text (their words), about "setup", status "new", createdAt (now).

If the test failed, don't rewrite the prompt. Tell them plainly what failed.
