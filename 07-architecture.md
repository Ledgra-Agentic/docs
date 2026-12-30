# Architecture

_A modular web application with durable records and background execution._

## Application components

| Layer           | Implementation                                                                                           |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| Web             | React, TypeScript, Vite, shared UI primitives, and a decorative React Three Fiber world.                 |
| API             | NestJS services for authentication, ownership checks, catalogs, workspace operations, and run admission. |
| Worker          | BullMQ processing over Redis for standard runs and experimental missions.                                |
| Database        | MongoDB Atlas with Prisma models, UUID document identifiers, and managed indexes.                        |
| Executor        | An authenticated service that runs bounded generated software checks in Docker.                          |
| Shared packages | Contracts and utilities for agent execution, data access, presentation, and extension boundaries.        |

## Data and execution flow

The browser reads and updates workspace records through the API. MongoDB Atlas is the source of truth. Redis supports execution queues and worker readiness signals; the browser does not act as the job scheduler.

A persisted dispatch record bridges database admission and queue delivery. Workers claim runs using execution tokens. Completion writes require a matching claim and running state, preventing a stale worker from overwriting a cancellation or another attempt.

The interface polls saved records for updates. The spatial world displays a bounded selection of agents and projects; full directories remain available in the workspace. Decorative motion is local rendering and does not mutate project progress.

## Deployment boundary

The default production configuration deploys the web application and API together through Vercel Services, with MongoDB Atlas storing workspace records. AI execution is optional: it needs managed Redis and a BullMQ worker, and stays paused until both are configured. A production build synchronizes collection indexes before the API is released. A local MongoDB replica set and Redis are also available for development.

Secrets belong in server-side configuration. Vite-prefixed settings are public browser configuration and must not contain provider keys. Health checks report database/Redis readiness; configuration alone does not prove that provider credentials, billing, or a selected model are valid.

---

Previous: [Collaboration & handoffs](06-collaboration.md) · [Contents](README.md) · Next: [Software missions](08-software-missions.md)
