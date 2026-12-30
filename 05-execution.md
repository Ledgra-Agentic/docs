# Task execution

_From a focused brief to a saved, inspectable result._

## The standard execution flow

The user creates a task, assigns an eligible agent, and selects Run task. The API checks workspace ownership, runtime readiness, and account limits. It saves a run with a snapshot of the relevant task, project brief, agent instructions, and selected prior result.

The run is dispatched through the background queue. A worker claims the attempt and calls the configured OpenAI model. On completion, output text, model information, token usage, task state, project progress, and the completion event are persisted together.

- Define a specific deliverable in the task brief.
- Optionally select a completed result from the same project.
- Start a run and follow queued, running, or terminal status.
- Inspect the saved response and decide whether to accept, revise, or hand it off.

## What an outcome means

| State     | Interpretation                                                                       |
| --------- | ------------------------------------------------------------------------------------ |
| Queued    | The attempt is admitted and waiting for a worker.                                    |
| Running   | A worker has claimed the attempt and is processing it.                               |
| Succeeded | A response was generated and saved. Its content still needs appropriate review.      |
| Failed    | The attempt stopped with an error category. A new attempt can be created explicitly. |
| Cancelled | The user cancelled the attempt; late results cannot replace that state.              |

## Limits, recovery, and costs

Output caps, timeouts, concurrency settings, and per-account admission limits bound the work. An output-limit error means the response did not fit the configured generation cap. Smaller tasks or an adjusted deployment limit may be appropriate.

Worker leases allow interrupted jobs to be recovered. Database finalization is protected against stale workers, but provider billing is not exactly once: a crash after the provider accepts a request can lead to another provider call during recovery. Cancellation also cannot guarantee that already-performed provider work will not be billed.

---

Previous: [Agents & projects](04-agents.md) · [Contents](README.md) · Next: [Collaboration & handoffs](06-collaboration.md)
