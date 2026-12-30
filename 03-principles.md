# Design principles

_Clear authority, visible evidence, and continuity between tasks._

## Human direction

The user owns the brief and decides what constitutes success. The standard workflow starts with a deliberate task assignment and an explicit run. Users can revise instructions, cancel runs, pause agents, and archive projects.

Specialization is expressed through agent instructions. It does not create separate human expertise, independent accountability, or a guarantee that a reviewer will detect every defect.

## Evidence before appearance

A model response, a completed run, a passing test, and a deployed application are different kinds of evidence. The interface and documentation should preserve those distinctions. A successful text-generation run means a response was produced and saved; it does not mean the generated software was installed or tested.

Decorative walking is separate from execution. A moving robot does not imply that the corresponding agent is browsing, trading, or performing external actions.

## Continuity through records

A project should retain its brief, team, tasks, and previous attempts. Results are saved so a person can inspect them, compare revisions, or deliberately pass one forward. Failed attempts remain part of the execution history rather than being presented as completed work.

## Bounded capability

Capabilities should come from explicit implementations and deployment settings, not from a role name or a compelling animation. The standard task runner produces text. The experimental mission runner adds a narrow software execution environment. Financial transactions, live browsing, and arbitrary host access are not implied by either interface.

---

Previous: [Vision & purpose](02-vision.md) · [Contents](README.md) · Next: [Agents & projects](04-agents.md)
