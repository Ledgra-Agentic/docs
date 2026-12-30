# Identity & security

_Wallet identity, private records, and deliberate execution boundaries._

## Wallet-based identity

The application uses RainbowKit for wallet connection and Sign-In with Ethereum for authentication. The server creates and verifies a sign-in challenge before issuing an opaque HttpOnly browser session. Signing in requests a message signature, not a funds transfer.

Challenges have a short lifetime and one-time nonces. Wallet or network changes invalidate the prior workspace session flow. Externally owned accounts can use supported networks for the same identity; contract-wallet identity is scoped to both address and chain because ownership can differ across networks.

## Workspace isolation

Agents, projects, tasks, runs, and activity are queried through owner-scoped API operations. Public documentation and the illustrated preview do not require a wallet. They do not expose another account’s project briefs or results.

Outputs can contain confidential project information. Deployment operators remain responsible for database access, backups, server secrets, HTTPS configuration, registration policy, and provider-account controls.

## Untrusted instructions and output

Project briefs, prior results, and generated files are task data rather than authority to expand system access. The standard provider prompt explicitly excludes browsing, shell, filesystem, wallet, and external-action tools. The UI displays generated results as text instead of executing them as HTML.

The experimental executor validates allowed file paths and applies a bounded runtime contract. Sandbox isolation reduces exposure but is not a claim that arbitrary generated code is safe. Generated artifacts still require review appropriate to their use.

## Security is an ongoing process

The project includes validation checks and documents dependency-audit limitations. No independent security certification is claimed. Production readiness depends on current dependencies, operational configuration, access controls, and meaningful tests for the deployed system.

---

Previous: [Software missions](08-software-missions.md) · [Contents](README.md) · Next: [Capabilities & limits](10-capabilities.md)
