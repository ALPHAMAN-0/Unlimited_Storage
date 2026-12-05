# 9. Architecture decisions

The decision records are in [../adr/](../adr/README.md). Each one follows the Nygard format from adr.github.io. All of them were backfilled from the code on 2026-12-05, so their dates are either the earliest evidence or `unknown`.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [ADR-0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [ADR-0002](../adr/0002-nextjs-app-router-monolith.md) | Use one Next.js App Router app for UI and API | accepted | unknown |
| [ADR-0003](../adr/0003-store-file-bytes-in-telegram-channel.md) | Store file bytes as messages in a private Telegram channel | accepted | unknown |
| [ADR-0004](../adr/0004-sqlite-prisma-libsql-metadata.md) | Keep metadata in SQLite through Prisma and LibSQL | accepted | 2026-03-25 |
| [ADR-0005](../adr/0005-telegram-login-and-iron-session.md) | Sign in with the Telegram Login Widget and an encrypted session cookie | accepted | unknown |
| [ADR-0006](../adr/0006-swr-and-zustand-client-state.md) | Use SWR for server data and Zustand for upload progress | accepted | unknown |

Adding a decision: copy [the template](../adr/template.md), take the next number, add a row to the [ADR index](../adr/README.md) and to this table.
