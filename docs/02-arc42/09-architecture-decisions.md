# 9. Architecture decisions

Each significant decision has an ADR in [`../04-adr/`](../04-adr/README.md), in MADR 4.0 format. The table below is the index of those records.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [ADR-0002](../04-adr/0002-nextjs-app-router-monolith.md) | Use one Next.js App Router app for UI and API | accepted | 2026-03-26 |
| [ADR-0003](../04-adr/0003-store-file-bytes-in-telegram-channel.md) | Store file bytes as messages in a private Telegram channel | accepted | 2026-03-26 |
| [ADR-0004](../04-adr/0004-sqlite-prisma-libsql-metadata.md) | Keep metadata in SQLite through Prisma and LibSQL | accepted | 2026-03-26 |
| [ADR-0005](../04-adr/0005-telegram-login-and-iron-session.md) | Sign in with the Telegram Login Widget and an encrypted session cookie | accepted | 2026-03-26 |
| [ADR-0006](../04-adr/0006-swr-and-zustand-client-state.md) | Use SWR for server data and Zustand for upload progress | accepted | 2026-03-26 |
| [ADR-0007](../04-adr/0007-split-upload-path-at-50-mb.md) | Send files over 50 MB through MTProto and smaller files through the Bot API | accepted | 2026-03-26 |

The dates are the earliest evidence in git. The repository history starts on 2026-03-26, so the first commit is the earliest evidence for the decisions that were already in the code then. Those decisions may be older.

To add a decision, copy the [template](../04-adr/template.md), take the next number, and add a row to the [ADR index](../04-adr/README.md) and to this table.
