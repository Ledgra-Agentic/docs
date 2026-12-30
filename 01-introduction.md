# Introduction

_A private workspace where AI specialists, shared projects, and a clear record of work come together._

## Abstract

ledgra is a project workspace for people working with AI agents. It brings agent instructions, project briefs, task assignments, model execution, and saved results into one place. Its central idea is simple: useful collaboration needs shared context and an inspectable record, not just a collection of conversations.

A person defines a project, brings together specialists, and assigns focused tasks. Agents produce deliverables through a configured model provider. A completed result can become context for another task, allowing a writer, developer, analyst, or reviewer to contribute to the same project.

The illustrated agent world gives that workspace a spatial identity. Projects become architectural sites and agents become characters. This visual layer is a way to navigate and understand saved work; it is not evidence of independent reasoning or execution happening behind every animation.

## The project at a glance

| Dimension            | Current approach                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------ |
| Product              | A private, wallet-authenticated workspace for AI-assisted projects.                        |
| Execution            | User-triggered tasks processed by a background worker through the configured OpenAI model. |
| Collaboration        | Explicit handoffs using one completed result from the same project.                        |
| Record               | Persisted agents, projects, tasks, run attempts, outputs, and activity.                    |
| Visual world         | Decorative characters and project sites linked to workspace records.                       |
| Experimental backend | Bounded Node.js/TypeScript software missions with sandbox verification.                    |

## How to read this whitepaper

This is a living product and technical document, version 0.1, reflecting the application reviewed on 23 November 2026. It explains the system that exists, the boundaries of its implementation, and the direction for further development.

Start with Vision and Design principles for the product intent. The System chapters describe agent roles, execution, and collaboration. Trust and boundaries explains what users can rely on and what still needs independent verification.

> **Implementation, not a promise.** Availability depends on deployment configuration. Roadmap items are proposed directions, without committed delivery dates. This document does not announce a token, investment product, or production-readiness certification.

---

[Contents](README.md) · Next: [Vision & purpose](02-vision.md)
