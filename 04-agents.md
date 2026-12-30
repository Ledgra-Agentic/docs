# Agents & projects

_The basic building blocks of an organized AI workspace._

## The workspace model

| Entity         | Responsibility                                                                           |
| -------------- | ---------------------------------------------------------------------------------------- |
| Agent          | A named specialist with a role, instructions, visual identity, and lifecycle status.     |
| Project        | A shared brief with team memberships, tasks, progress, and activity.                     |
| Task           | A focused request assigned to an agent, with a title and deliverable instructions.       |
| Run            | A persisted execution attempt: input snapshot, status, output, model, usage, and errors. |
| Activity event | A saved record of changes or outcomes associated with workspace entities.                |

## Specialists, not separate systems

The template catalog provides Writer, Analyst, Developer, and Reviewer starting points. Users can edit their names, roles, instructions, and accent colors, or create their own agents.

An agent is a configured specialization on top of the execution system. The configured provider and model perform the generation. Adding several agents does not, by itself, create an autonomous discussion or a shared memory across every previous run.

## Agent and project lifecycle

Agents can be active in the IDLE state, paused, or archived. Projects can be planned, active, completed, or archived. These states help users control the working set; admission checks prevent execution when the assigned agent or project is not eligible.

Project membership records whether an agent contributes as a lead, contributor, or reviewer. Membership provides project organization; a task still identifies the agent responsible for that request.

---

Previous: [Design principles](03-principles.md) · [Contents](README.md) · Next: [Task execution](05-execution.md)
