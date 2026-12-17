# Wimlan's Agents

Reusable AI agents and skills for code review and project documentation.

## Agents

| Agent | Purpose |
| --- | --- |
| [Reviewer](.github/agents/reviewer.agent.md) | Read-only review of correctness, security, and accessibility. Reports actionable findings without editing files. |
| [Architecture Docs](.github/agents/architecture-docs.agent.md) | Maintains architecture and usage documentation in the repository. Can also review external project notes and apply explicitly approved updates. |

The agents use focused [skills](.github/skills/) for code review, security,
accessibility, architecture, usage documentation, and project-note review.

## External files

Some agents can write to files outside the repository. The Architecture Docs
agent uses the [Project Notes Review skill](.github/skills/project-notes-review/SKILL.md)
for external planning notes. It writes only explicitly approved changes in the
folder matching the current project and never edits another project's notes.

The notes root is configured in that skill. Check it before using the notes
workflow on another machine.

Architecture and usage documentation stay in the repository, versioned with the
code. External notes hold plans, tasks, findings, and learnings and should link to
repository documentation rather than duplicate it.
