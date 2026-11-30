### 3e. Wrap up

Tell them, in a few short lines:

- what this setup built: their instructions for Claude, `my-voice`, `my-design` and `my-board` (whichever they made), and their Daily Plan; and that the skills work in any chat, not just here

- where their Daily Plan is, and that it's private
- that it updates every morning at the time you set, and that they can open the "Daily Plan morning run" scheduled task and press Run now any time
- that they can add or tick off tasks on the page, or by telling Claude, for example "add 'call the venue' to my Daily Plan for today"
- that if anything isn't right, they press **Teach** on the task or email, or use **Teach your Daily Plan** on the Morning brief, and say what they'd like in their own words. It applies from the next morning
- that suggested replies learn from their edits, so editing a reply before they save or copy it is the best way to make it sound like them
- that the **People** tab fills up over the coming days with what it learns about the people they work with, from their email, meetings and notes only, and that they can remove anyone
- that the Morning brief has a **Slipping** section for things drifting, each with why it matters and a next move
- if they set goals, that the **Goals** tab (or **Your OKRs**) shows each one with what they've done towards it, that they can add their own notes, edit, move or remove any line, and set where each one stands, and that the weekly review reads their words first. When they tick off a task that isn't linked to a goal, the page asks whether it counts. Then give them the line under "Log wins from any Claude chat" on the Goals tab and walk them through pasting it into claude.ai Settings, then Account, in the box called "Instructions for Claude" (on a new line if something is already there), so any chat offers to log finished work (a published post, a sent proposal) to their goals
- that the **How it thinks** tab shows what matters to it (stakes, priorities in order, people) and they can change it any time
- that some tasks and emails get a **Claude can help** button: it opens a new Claude chat with the request written in, and they press send. In the Claude desktop app that chat opens in their web browser, so the page also copies the request: if no browser tab appears, they start a new chat and paste it in. Under **When Claude takes something on** on the How it thinks tab they choose whether Claude asks first, checks in or just does it, and how deep it goes
- that once a quarter on the cycle they chose (or sooner if their time drifts far from their priorities) a **strategy review** card appears on the Morning brief, with the evidence from the last 90 days and a button that starts a conversation with Claude to update their direction; nothing in How it thinks changes until they say yes
- that a **Review** tab appears each week for the first four weeks, at the time they chose, and the brief reminds them. It takes about 15 minutes and is how it learns what matters to them
- that if they build a voice skill later (usually called my-voice), they can tell Claude "use my-voice in my Daily Plan morning run" and it will update the run
- that they can change anything by asking Claude, for example "include meetings from my Fathom account" or "stop sorting newsletters into FYI"
- that if they connect another email account later, the morning brief says "New email account found" and asks whether to add it; or they can tell Claude "add my other email to my Daily Plan" at any time, in a Cowork task
- that to remove it completely, they delete both Daily Plan scheduled tasks and then the Daily Plan artifact

Then give them a short summary to keep, in a code block, with no links, email content, task text or meeting content:

```
Daily Plan setup, <date>
Time zone: <IANA zone>. Morning run at <time> local.
Tabs on: Morning brief, All tasks<, Today><, This week><, Email><, Goals>
Email: <one key and app per account, for example "work (Gmail), personal (Gmail)">, <"sorting on" or "off, read for tasks only">
Calendar: <app>
Meeting notes: <sources, or "none">
Task lists pulled in: <sources, or "none">
Team chat: <sources and channels, or "none">
Projects: <comma-separated list>
Instructions for Claude: <saved / not saved>
Skills: <my-voice, my-design, my-board, as made, or "none">
Look: <"default" or "my-design">
Design system: <name, then "organisation default" or "pointer in Instructions for Claude", or "none">
Weekly review: <day and time>
Strategy review: <"calendar quarters", "financial year from <month>" or "on <dates>">, ready two weeks before each one, or earlier on drift
Top priorities: <first three, in order>
Goals: <"N OKRs for <period>", "N goals", or "none">
Your numbers: <labels, or "none">
Approval setting: <auto / asks>
Send protection: <set / declined>
Test run: <worked / failed: one-line reason>
```
