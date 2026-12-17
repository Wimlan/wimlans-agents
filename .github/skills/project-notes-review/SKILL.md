---
name: project-notes-review
description: >
  At the end of a work session, review its useful project-specific information
  and suggest concise updates to that project's planning notes. Never make
  changes without the user's explicit approval.
---

# Project Notes Review

Use this skill when the user asks to review or update project notes, especially
at the end of a work session.

These external notes hold planning, findings, and project knowledge. Keep
maintained architecture and usage documentation in the repository and link to it
from notes rather than maintaining duplicate copies. Do not move existing external
documentation without explicit approval.

## Project boundary

- The notes root is `C:\Users\wilma\Documents\Projektplanering\Projects`.
- Identify the current project from the Git repository root's folder name; if
  there is no Git root, use the workspace folder name.
- Work only in the direct child folder whose name exactly matches that project
  name (case-insensitive for Windows). Do not search, read, or write any other
  project folder.
- If the matching folder is missing or the project name is unclear, stop and
  ask the user which project folder to use. Never guess or fall back to another
  project.

## Review and suggestions

At the end of the session, use only information established in the session and
the matching project's notes. Suggest only useful, non-duplicate updates.
Classify them by the existing folders:

- `tasks`: urgent or important work that needs doing.
- `findings`: smaller observations or follow-ups that do not warrant a task.
- `plans`: the plan and progress for work currently in progress; use one plan
  file per task.
- `learnings`: project knowledge the user wants to remember.
- `structure`: project-specific architecture and other structural facts.
- `docs`: documentation information.

Keep Markdown short. Present suggestions grouped by destination file, with the
proposed concise text and a brief reason. If there is nothing worth recording,
say so. Do not create, edit, move, or delete project files just because this
review was requested.

## Approval and edits

- Wait for explicit approval before applying suggestions. Approval applies only
  to the suggestions or changes the user clearly approved.
- A direct instruction to add or move specific information is approval for
  that action only. If a move's destination or scope is unclear, ask first.
- After approval, change only the approved content in the matching project
  folder. Preserve unrelated content and report what changed.
- Never edit another project's files, even if a note refers to that project.

## Task and finding file limits

- Keep each `tasks-XX.md` and `findings-XX.md` file to at most 15 list items.
  Count list entries, not headings or blank lines.
- Follow the existing numbering convention (for example, `tasks-01.md`,
  `tasks-02.md`). If no numbered file exists, use `-01`.
- When the latest file already has 15 items, put an approved new item in the
  next numbered file; do not add a 16th item. Create that file only when the
  user has approved the addition.
- Do not split or move existing items unless the user asks.
