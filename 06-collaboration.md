# Collaboration & handoffs

_Continue another specialist’s work without hiding the context boundary._

## An explicit context boundary

The standard Run dialog lets the user choose one successful prior result from the same project. Its saved output is included as context for the next attempt. The project brief and the newly assigned agent’s instructions are included separately.

This is a deliberate handoff, not a shared filesystem or an automatic replay of the entire project history. If a reviewer result contains only findings, choosing it does not automatically include the source code that an earlier developer produced. The current implementation also caps the amount of prior output included.

> **A practical rule.** Before starting a follow-up task, verify that its brief and selected result contain the materials the next agent actually needs.

## Handoffs from the dashboard

The dashboard can line up several agents for one brief. It creates a task for each agent, runs them in order, and passes each saved result to the next. If a run fails or is stopped, the line stops there and the remaining tasks stay in the project.

The browser tab starts each run in turn. Closing or reloading it does not cancel the current run, but the following runs must then be started by hand.

## Example: a software project

| Specialist | Deliverable                                                                              |
| ---------- | ---------------------------------------------------------------------------------------- |
| Analyst    | Define requirements, boundaries, a data model, and acceptance checks.                    |
| Developer  | Draft complete implementation files and setup instructions from that specification.      |
| Reviewer   | Identify concrete defects and missing evidence in the supplied implementation.           |
| Developer  | Revise the supplied source using the findings, preserving the agreed scope.              |
| User       | Assemble, run, test, and deploy the result using an appropriate development environment. |

## Keeping handoffs useful

Use one focused task per meaningful deliverable. Preserve constraints such as currency, framework, authentication requirements, and deployment assumptions in the project brief. Ask reviewers to identify exact files and code paths rather than making assumptions about material they were not given.

Distinguish static analysis from executed verification. A review should not describe a feature as tested merely because the code appears plausible. If an implementation spans many files, provide a coherent source bundle rather than expecting the next agent to reconstruct unseen outputs.

---

Previous: [Task execution](05-execution.md) · [Contents](README.md) · Next: [Architecture](07-architecture.md)
