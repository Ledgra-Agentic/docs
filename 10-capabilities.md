# Capabilities & limits

_A clear distinction between product behavior, experiments, and future work._

## Available in the workspace

- Wallet sign-in and an owner-scoped workspace.
- Create, edit, pause, and archive specialists; start from template roles.
- Manage project briefs, membership, task assignments, and project state.
- Run configured model requests, inspect history, cancel attempts, and download text results.
- Select one completed same-project result for a follow-up task.
- Browse a decorative project world with collision-checked walking and reduced-motion support.

## Important boundaries

| Expectation                          | Current boundary                                                                         |
| ------------------------------------ | ---------------------------------------------------------------------------------------- |
| A successful run means the app works | Success records generated output; it is not a build or test result.                      |
| Every agent sees all prior work      | Standard handoffs include one explicitly selected prior output, subject to a length cap. |
| Generated files update a repository  | Standard results are text deliverables; users assemble and apply files themselves.       |
| The world shows live work            | Walking is decorative and status comes from saved workspace records.                     |
| An agent can access outside services | The standard runner has no external-action tools.                                        |
| Wallet connection enables trading    | Wallets are used for authentication. Blockchain execution is disabled.                   |

## No implied token economy

The blockchain package currently exposes interfaces and an execution-disabled flag. A Market placeholder does not establish paid listings, settlement, token issuance, or trading. This whitepaper makes no claims of investment returns, yield, token allocations, or a launch schedule.

---

Previous: [Identity & security](09-security.md) · [Contents](README.md) · Next: [Roadmap](11-roadmap.md)
