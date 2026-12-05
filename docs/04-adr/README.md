# Architecture Decision Records

This folder records the significant technical decisions of Unlimitade Storage in the [MADR](https://adr.github.io/madr/) format (version 4): one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-nextjs-app-router-monolith.md) | Use one Next.js App Router app for UI and API | accepted | 2026-03-26 |
| [0003](0003-store-file-bytes-in-telegram-channel.md) | Store file bytes as messages in a private Telegram channel | accepted | 2026-03-26 |
| [0004](0004-sqlite-prisma-libsql-metadata.md) | Keep metadata in SQLite through Prisma and LibSQL | accepted | 2026-03-26 |
| [0005](0005-telegram-login-and-iron-session.md) | Sign in with the Telegram Login Widget and an encrypted session cookie | accepted | 2026-03-26 |
| [0006](0006-swr-and-zustand-client-state.md) | Use SWR for server data and Zustand for upload progress | accepted | 2026-03-26 |
| [0007](0007-split-upload-path-at-50-mb.md) | Send files over 50 MB through MTProto and smaller files through the Bot API | accepted | 2026-03-26 |

ADRs 0001 to 0006 were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. ADR-0007 is new. Dates are the earliest evidence in git.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is final, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
