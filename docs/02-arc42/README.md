# Architecture (arc42)

**Last updated:** 2026-12-06

Unlimitade Storage is a web file manager. It stores file contents as messages in a private Telegram channel. A Next.js application (App Router, TypeScript) serves the user interface and the API routes. A SQLite database, accessed through Prisma, holds the metadata: users, folders, file names, sizes and Telegram IDs. Users sign in with the Telegram Login Widget, and the server keeps an encrypted session cookie. The repository has no test suite and no CI configuration.

## Sections

| § | Section | Summary |
|---|---------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, key features, five quality goals and stakeholders. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical constraints (Next.js 16, the 50 MB upload split, the SQLite file), no CI or tests, and code conventions. |
| 3 | [Context and scope](03-context-and-scope.md) | Business and technical context: the browser, the Telegram APIs and the SQLite file. |
| 4 | [Solution strategy](04-solution-strategy.md) | One app, Telegram storage for bytes, SQLite for metadata, Telegram sign-in. Each choice links to an ADR. |
| 5 | [Building block view](05-building-block-view.md) | Level 1 blocks of the app, the API routes, the Telegram library and the client, with source paths. |
| 6 | [Runtime view](06-runtime-view.md) | Sequence diagrams for sign-in, upload, download and delete. |
| 7 | [Deployment view](07-deployment-view.md) | Build and run commands, hosting notes and environment variable names. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, session, route protection, validation, errors, persistence and rate limiting. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of the seven ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and nine quality scenarios with their status. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Twenty risks seen in the code, with mitigations. |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms. |

## Quick tour

For a ten-minute overview, read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks). Then read the [C4 Level 2 container diagram](../03-c4-model/02-container.md).

## Related

- Repository overview and setup: [../../README.md](../../README.md)
- Short architecture map written earlier: [../../ARCHITECTURE.md](../../ARCHITECTURE.md)
- Decision records: [../04-adr/README.md](../04-adr/README.md)
- Requirements: [../05-rtm/README.md](../05-rtm/README.md)
- Diagrams: [../03-c4-model/README.md](../03-c4-model/README.md)
