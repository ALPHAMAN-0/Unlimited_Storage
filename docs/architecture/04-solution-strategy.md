# 4. Solution strategy

Each choice below is recorded in an ADR. The ADR holds the context, the alternatives and the consequences.

| Area | Choice | Main reason (as stated in the repo) | ADR |
|------|--------|------------------------------------|-----|
| Structure | One Next.js App Router app for UI and API | One codebase and one deploy target. `unlimitade-storage/PLAN.md` calls this the starting choice. | [ADR-0002](../adr/0002-nextjs-app-router-monolith.md) |
| File bytes | Files are messages in a private Telegram channel | Free storage with no size limit on the total. The channel is the only copy of the bytes. | [ADR-0003](../adr/0003-store-file-bytes-in-telegram-channel.md) |
| Metadata | SQLite through Prisma with the LibSQL adapter | Zero setup and a single file. `PLAN.md` plans a move to a hosted database. | [ADR-0004](../adr/0004-sqlite-prisma-libsql-metadata.md) |
| Sign-in | Telegram Login Widget, HMAC check, encrypted cookie | No passwords to store. Uses the user's Telegram identity. | [ADR-0005](../adr/0005-telegram-login-and-iron-session.md) |
| Client state | SWR for server data, Zustand for upload progress | Cache and revalidation for lists. A small shared store for progress. | [ADR-0006](../adr/0006-swr-and-zustand-client-state.md) |
| Decisions | Record decisions as ADRs | Keeps the reasoning next to the code. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Quality approach

- **Isolation:** every server query takes the user ID from the session, so data is scoped per user. See [section 8](08-crosscutting-concepts.md).
- **Large files:** the upload route picks the Bot API for small files and MTProto for large ones. See [section 5](05-building-block-view.md).
- **Cost:** no paid service is required. The hosting choice is left open (README suggests Vercel).

## Structure approach

- Pages and layouts live in `unlimitade-storage/src/app/`.
- Server-only code lives in `unlimitade-storage/src/lib/`.
- Client code uses hooks in `unlimitade-storage/src/hooks/` and the store in `unlimitade-storage/src/stores/`.
- Shared UI is in `unlimitade-storage/src/components/`.
