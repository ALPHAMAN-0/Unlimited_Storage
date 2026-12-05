# Architecture Decision Records

Decisions for Unlimitade Storage. Each ADR is short and follows the Nygard format from adr.github.io. Start a new ADR from [template.md](template.md). Never rewrite an accepted ADR. Write a new one that supersedes it, and change the old status to `superseded by ADR-NNNN`.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-nextjs-app-router-monolith.md) | Use one Next.js App Router app for UI and API | accepted | unknown |
| [0003](0003-store-file-bytes-in-telegram-channel.md) | Store file bytes as messages in a private Telegram channel | accepted | unknown |
| [0004](0004-sqlite-prisma-libsql-metadata.md) | Keep metadata in SQLite through Prisma and LibSQL | accepted | 2026-03-25 |
| [0005](0005-telegram-login-and-iron-session.md) | Sign in with the Telegram Login Widget and an encrypted session cookie | accepted | unknown |
| [0006](0006-swr-and-zustand-client-state.md) | Use SWR for server data and Zustand for upload progress | accepted | unknown |

The ADRs are backfilled. They were reconstructed from the code on 2026-12-05. Dates are the earliest evidence in the repo, or `unknown`.
