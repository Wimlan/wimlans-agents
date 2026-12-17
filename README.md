# Wimlan's Agents

Reusable AI agents and skills for planning, code review, and project documentation.

## Agents

| Agent | Purpose |
| --- | --- |
| [Reviewer](.github/agents/reviewer.agent.md) | Read-only review of correctness, security, and accessibility. Reports actionable findings without editing files. |
| [Architecture Docs](.github/agents/architecture-docs.agent.md) | Maintains architecture and usage documentation in the repository. Can also review external project notes and apply explicitly approved updates. |
| [Planner](.github/agents/planner.agent.md) | Produces a scoped implementation plan without implementing changes. Saves it externally after approval and archives its summary after the user approves completed work. |

The agents use focused [skills](.github/skills/) for code review, security,
accessibility, architecture, usage documentation, and project-note review.

## External files

Some agents can write to files outside the repository. The Architecture Docs
and Planner agents use the [Project Notes Review skill](.github/skills/project-notes-review/SKILL.md)
for external planning notes. They write only explicitly approved changes in the
folder matching the current project and never edits another project's notes.

The notes root is configured in that skill. Check it before using the notes
workflow on another machine.

Approving a plan saves it to the matching external project's `plans/plan.md`.
After the work is finished and you approve its completion, a summary moves to
`plans/archive-plans.md` and the active plan is cleared. The archive keeps at most
10 plans; archiving removes the oldest summaries when that limit is exceeded.
An existing different active plan is never overwritten without confirmation.

Architecture and usage documentation stay in the repository, versioned with the
code. External notes hold plans, tasks, findings, and learnings and should link to
repository documentation rather than duplicate it.
