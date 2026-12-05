# Architecture (arc42)

**Last updated:** 2026-12-05

Unlimitade Storage is a web file manager that stores file contents as messages in a private Telegram channel. A Next.js application (App Router, TypeScript) serves the user interface and the API routes. A SQLite database, accessed through Prisma, holds the metadata: users, folders, file names, sizes and Telegram IDs. Users sign in with the Telegram Login Widget, and the server keeps an encrypted session cookie. The app has no test suite and no CI configuration in the repository.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md): purpose, features, quality goals, stakeholders.
2. [Architecture constraints](02-architecture-constraints.md): technical, organisational and convention constraints.
3. [Context and scope](03-context-and-scope.md): business and technical context, context diagram.
4. [Solution strategy](04-solution-strategy.md): main technology and structure choices, linked to ADRs.
5. [Building block view](05-building-block-view.md): level 1 and level 2 blocks, with source paths.
6. [Runtime view](06-runtime-view.md): sequence diagrams for login, upload, download and delete.
7. [Deployment view](07-deployment-view.md): how the app is built and run, and the environment variable names.
8. [Crosscutting concepts](08-crosscutting-concepts.md): authentication, authorization, validation, errors, persistence.
9. [Architecture decisions](09-architecture-decisions.md): index of all ADRs.
10. [Quality requirements](10-quality-requirements.md): quality tree and quality scenarios.
11. [Risks and technical debt](11-risks-and-technical-debt.md): risks seen in the code, with mitigations.
12. [Glossary](12-glossary.md): domain and technical terms.

## Related

- Repository overview and setup: [../../README.md](../../README.md)
- Short architecture map written earlier: [../../ARCHITECTURE.md](../../ARCHITECTURE.md)
- Decision records: [../adr/README.md](../adr/README.md)
- Requirements: [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md)
