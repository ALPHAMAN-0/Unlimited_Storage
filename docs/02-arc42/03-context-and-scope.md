# 3. Context and scope

This section shows who and what the system talks to. The diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Partner or user | Input to the system | Output from the system |
|-----------------|---------------------|------------------------|
| End user | Files to upload, folder names, search terms, favourite, rename and move actions. | File list, previews, downloads, search results. |
| Operator | Creates the Telegram bot and the private channel, and sets the environment variables. | A running app with a configured bot and channel. |
| Telegram account holder | Signs in through the Login Widget. | An authenticated session. |
| Telegram platform | Stores the file messages in the private channel. | File IDs, message IDs and file content on request. |

## Technical context

| Interface | Protocol / format | Used for | Source |
|-----------|-------------------|----------|--------|
| Browser to Next.js server | HTTPS, JSON, multipart upload with XHR | Pages and API calls | `unlimitade-storage/src/hooks/use-upload.ts`, `unlimitade-storage/src/hooks/use-files.ts` |
| Server to Telegram Bot API | HTTPS to `api.telegram.org`, bot token in the URL path | Send documents and thumbnails, read file paths, delete messages, download files | `unlimitade-storage/src/lib/telegram/bot.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/telegram/download.ts` |
| Server to Telegram MTProto | MTProto through the `telegram` package, API ID and session string | Upload files over 50 MB | `unlimitade-storage/src/lib/telegram/mtproto.ts` |
| Browser to Telegram Login Widget | HTTPS script from `telegram.org` | Telegram sign-in button and signed user data | `unlimitade-storage/src/components/auth/telegram-login.tsx` |
| Server to database | SQLite file through LibSQL, Prisma client | File, folder, user and tag metadata | `unlimitade-storage/src/lib/db.ts` |

Environment variable names are listed in [section 7](07-deployment-view.md). Values are never written in the docs.

## Scope

In scope: the Next.js app in `unlimitade-storage/`, its pages, API routes, database schema, UI and Telegram integration.

Out of scope:

- The Telegram platform, the hosting provider and the operator's Telegram account and channel.
- The `Obsidian Vault/` notes in the repository root. They describe the same code and are not used as a source here.
- The `docs/components/` notes. They are the project's own notes and are linked from the [documentation index](../README.md).

**Evidence:** `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/lib/telegram/bot.ts`, `unlimitade-storage/src/lib/telegram/mtproto.ts`, `unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/src/components/auth/telegram-login.tsx`.
