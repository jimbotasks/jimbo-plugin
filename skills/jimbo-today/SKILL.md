---
name: jimbo-today
description: Brief the user on their day from Jimbo, their to-do list. Use when they ask what's on their plate, what to work on next, for a briefing or stand-up, or what's waiting for them.
---

# What's on my plate

1. Call `get_today`. It has what the user picked for Today and This Evening, the latest briefing, what's due soon, the inbox count, proposals waiting for their decision and agent runs waiting for their review.
2. If the workspace is a git repository, find its Jimbo project: compare `git remote get-url origin` with the `repo_url` of each project from `list_projects`, ignoring `https://`, `git@`, a `:` or `/` before the owner, and a trailing `.git`. If one matches, `get_project` has its open to-dos.
3. Reply briefly, most important first:
   - Today's to-dos, calling out anything overdue or due soon.
   - What's waiting for the user: proposals and agent runs that need their review. Name them; the decision is theirs.
   - For this repository's project, the next two or three to-dos you could take on.
4. Suggest one next step. Change nothing in Jimbo unless the user asks.

If the user asks you to save this as their briefing, use `save_briefing`. Today is the user's own pick, so name the to-dos you'd suggest in the briefing rather than putting them on Today.
