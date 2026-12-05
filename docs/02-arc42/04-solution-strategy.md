# 4. Solution strategy

The strategy is one Next.js app that serves the UI and the API, stores file bytes in a Telegram channel and keeps metadata in SQLite. Each main choice is recorded as an ADR.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| One codebase, one deploy target | One Next.js 16 App Router app for pages, layouts and API route handlers. | [ADR-0002](../04-adr/0002-nextjs-app-router-monolith.md) |
| Free storage with no size limit on the total | Each file is one document message in a private Telegram channel. Images also get a thumbnail message. | [ADR-0003](../04-adr/0003-store-file-bytes-in-telegram-channel.md) |
| Files over 50 MB | Bot API for files up to 50 MB, MTProto above that. | [ADR-0007](../04-adr/0007-split-upload-path-at-50-mb.md) |
| Metadata with no database server | SQLite file through Prisma, with the LibSQL adapter. | [ADR-0004](../04-adr/0004-sqlite-prisma-libsql-metadata.md) |
| No passwords to store | Telegram Login Widget. The server checks the HMAC-SHA256 signature. An encrypted cookie holds the session. | [ADR-0005](../04-adr/0005-telegram-login-and-iron-session.md) |
| Fresh lists, small shared progress state | SWR for server data. Zustand for upload progress. | [ADR-0006](../04-adr/0006-swr-and-zustand-client-state.md) |
| Decisions kept with the code | Record decisions as ADRs in `docs/04-adr/`. | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## How the quality goals are met

- **Data isolation (NFR-03):** every server query takes the user ID from the session, so data is scoped per user. See [section 8](08-crosscutting-concepts.md).
- **Verified sign-in (NFR-01, NFR-02):** the login route checks the signature and the age of the login data before it sets the session. See [section 8](08-crosscutting-concepts.md).
- **Large files (FR-06):** the upload helper picks the Bot API for small files and MTProto for large ones. See [section 5](05-building-block-view.md).
- **Cost (NFR-08):** no paid service is required by the code. The README suggests Vercel for hosting and a hosted database before production.

## Structure approach

- Pages and layouts live in `unlimitade-storage/src/app/`.
- Server-only code lives in `unlimitade-storage/src/lib/`.
- Client code uses hooks in `unlimitade-storage/src/hooks/` and the store in `unlimitade-storage/src/stores/`.
- Shared UI is in `unlimitade-storage/src/components/`.
- Database schema and migrations are in `unlimitade-storage/prisma/`.

**Evidence:** `unlimitade-storage/package.json`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/auth/validate.ts`, `unlimitade-storage/src/stores/upload-store.ts`, `unlimitade-storage/PLAN.md` (the choice of Approach 1 is recorded there).
