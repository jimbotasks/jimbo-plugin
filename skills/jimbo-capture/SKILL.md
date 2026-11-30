---
name: jimbo-capture
description: Add to-dos to Jimbo, the user's to-do list, from the work at hand - follow-ups, TODOs found in code, things to remember. Use when the user says "add this to Jimbo", "remind me to" or "make a to-do", or asks you to note follow-ups at the end of a piece of work.
---

# Capture to-dos

1. Decide where they go. If the user names a project, use it. Otherwise, if the workspace is a git repository whose remote matches a project's `repo_url` (from `list_projects`), file them there. If neither, leave out `project_id`: they go to the inbox, which the user sorts.
2. Don't add one twice. Search with `list_tasks`, giving the key words as `query` (and the `project_id`, if you have one).
3. `capture` each one. The first line of `text` becomes the title: a short action, in the user's words where you have them ("Retry sync when the server answers 503"). Put context on the lines after it: file paths, links, the error, why it matters. For a possibility rather than a commitment (an idea), capture it with the account's Idea tag (`list_tags`) in `tag_ids`, then `update_task` it to state `someday`.
4. When one can't start until another to-do is done, link them: `link_tasks` with the new one, kind `blocked_by`, and the other.
5. Tell the user what you added and where, one line each.

Leave dates, reminders and tags off unless the user asks for them.
