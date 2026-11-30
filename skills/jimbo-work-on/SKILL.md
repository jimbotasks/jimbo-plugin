---
name: jimbo-work-on
description: Take on a to-do from Jimbo, the user's to-do list, do the work, and report back in Jimbo. Use when the user asks you to work on, pick up or finish a Jimbo to-do, or to do the next thing on their list for this project.
---

# Work on a Jimbo to-do

1. Find it. If the user named it, search with `list_tasks` and a `query`. For "the next one", take the first open to-do in the project whose `repo_url` matches this repository's git remote (`list_projects`, then `get_project`), and check with the user that it's the one.
2. Read it all with `get_task`. Its notes are the user's spec: work from them, not just the title, and do every part they ask for. Its checklist has the steps.
3. Record the work before you start: `create_agent_run` with the to-do's id as `task_id`, a `kind` (`code`, `research`, `draft` or `other`) and a `brief` giving the outcome, context and constraints.
   - If Jimbo answers that the to-do isn't handed to an agent yet, `propose_change` with kind `set_owner`, change `{"owner": "agent"}` and a short reason, then ask the user. If they say yes in this conversation, record it with `decide_proposal` (`accept`) and create the run. If not, stop: it's still theirs.
   - If Jimbo answers that it's blocked by another to-do, tell the user which one, and offer to work on that first. Don't take the link off yourself: it's theirs to decide the block no longer holds.
4. Do the work. As each checklist step is confirmed done, tick it off with `update_checklist_item`.
5. Report back with `update_agent_run`: status `needs_review` (or `failed`), a plain-words `result_summary` of what you did and anything left undone, and the pull request or branch as `external_url`.
6. Keep the user's notes. `update_task` replaces the notes it's given, so send the existing notes with your outcome added below them, never your outcome alone.
7. Mark the to-do done (`update_task`, `state` `done`) only once the work is confirmed finished: merged, shipped, or the user says so. Otherwise leave it open for their review. Capture any follow-ups you found as new to-dos (`capture`).
