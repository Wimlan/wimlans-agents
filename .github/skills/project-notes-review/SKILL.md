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
- `plans`: the approved active plan in `plan.md` and completed-plan summaries
  in `archive-plans.md`, following the lifecycle below.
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

## Plan lifecycle

- Present a proposed plan in chat first. When the user explicitly approves it,
  write the approved content to `plans/plan.md` inside the matching external
  project folder. This approval authorizes the save; no separate request is needed.
- Keep one active plan, including its title, approval date, scope, implementation
  steps, validation criteria, and any established progress.
- If `plan.md` already contains a different active plan, stop and ask before
  replacing it. Preserve unrelated content and do not migrate other plan files
  without approval.
- Archive only after the work is finished and the user explicitly approves its
  completion. Initial plan approval does not authorize archiving or imply success.
- Move a concise summary to `plans/archive-plans.md`: title, original approval date,
  completion approval date, outcome, actual validation results, and remaining
  limitations. Never invent successful checks.
- Store each summary as one `##` entry, oldest first and newest last, with no nested
  `##` headings. Keep at most 10 plan entries. After adding a summary, remove whole
  oldest entries from the beginning until no more than 10 remain; preserve unrelated
  archive content. Completion approval authorizes this retention cleanup.
- Check for an existing summary of the same plan before appending so retries do
  not duplicate it. If existing entries cannot be counted or ordered reliably,
  ask before restructuring or removing them.
- Write and verify the archive summary and entry count before clearing the
  corresponding active-plan content from `plan.md`. Leave the active plan intact
  and report an error if archiving fails. Never clear an unrelated active plan.
- Create these files only at the approved lifecycle step. Report the saved files
  and any oldest summaries removed.

## Task and finding file limits

- Keep each `tasks-XX.md` and `findings-XX.md` file to at most 15 list items.
  Count list entries, not headings or blank lines.
- Follow the existing numbering convention (for example, `tasks-01.md`,
  `tasks-02.md`). If no numbered file exists, use `-01`.
- When the latest file already has 15 items, put an approved new item in the
  next numbered file; do not add a 16th item. Create that file only when the
  user has approved the addition.
- Do not split or move existing items unless the user asks.
