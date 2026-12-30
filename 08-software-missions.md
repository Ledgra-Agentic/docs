# Software missions

_An experimental backend for planning, writing, checking, and reviewing compact software._

## Implementation status

The application contains an autonomous mission API, worker, checkpoint model, and sandbox executor. The standard workspace UI does not currently expose a complete mission creation and monitoring flow. Backend code availability should not be presented as a finished end-user feature.

A mission defines a goal and bounded limits for tasks, repairs, model calls, duration, and token usage. Its planner, developer, and reviewer roles operate through persisted stages rather than an unrestricted conversation.

> **Experimental backend.** This path requires configured model access, a running worker/executor, and a prepared sandbox image. It is separate from the standard text-generation workflow.

## The mission pipeline

The planner decomposes the goal into a small sequence of implementation tasks. The developer returns a complete source workspace. The executor compiles TypeScript and runs the generated tests. Failed checks or a blocking review can return the mission to repair, within its configured limits.

A successful mission requires a passing verification report and reviewer approval. Source files, supporting configuration, and verification output can be exported through the backend artifact endpoint. These checks provide evidence about that generated test suite; they do not establish that every requested behavior or production risk has been covered.

## The supported runtime

The generated-software contract targets Node.js 22, TypeScript, standard-library modules, local source, tests, and static assets. Package and compiler configuration are supplied by the platform. Runtime npm dependencies, network browsing, external databases, and credentials are not available inside this contract.

The Docker execution path disables networking and applies resource limits. It is suited to compact APIs, CLI tools, libraries, and static assets served by a Node server. It is not a general Next.js and PostgreSQL deployment environment, and it does not automatically publish an application.

---

Previous: [Architecture](07-architecture.md) · [Contents](README.md) · Next: [Identity & security](09-security.md)
