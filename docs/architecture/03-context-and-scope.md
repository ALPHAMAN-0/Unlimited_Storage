# 3. Context and scope

## Business context

| Partner or user | Input to the system | Output from the system |
|-----------------|---------------------|------------------------|
| End user | Files to upload, folder names, search terms, favourite and rename actions. | File list, previews, downloads, search results. |
| Telegram account owner | Creates the bot and the private channel, and signs in with the Login Widget. | Authenticated session. |
| Telegram platform | Stores the file messages in the private channel. | File IDs, message IDs and file content on request. |

## Technical context

| Interface | Protocol | Used for | Source |
|-----------|----------|----------|--------|
| Browser to Next.js server | HTTPS, JSON, multipart upload with XHR | Pages and API calls | `unlimitade-storage/src/hooks/use-upload.ts`, `unlimitade-storage/src/hooks/use-files.ts` |
| Server to Telegram Bot API | HTTPS (`api.telegram.org`) | Upload documents and thumbnails, read file paths, delete messages, download files | `unlimitade-storage/src/lib/telegram/bot.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/telegram/download.ts` |
| Server to Telegram MTProto | MTProto through the `telegram` package | Upload files over 50 MB | `unlimitade-storage/src/lib/telegram/mtproto.ts` |
| Browser to Telegram widget script | HTTPS (`telegram.org`) | Telegram Login Widget | `unlimitade-storage/src/components/auth/telegram-login.tsx` |
| Server to database | SQLite file through LibSQL | Metadata | `unlimitade-storage/src/lib/db.ts` |

## Context diagram

```mermaid
flowchart LR
    User["End user browser"]
    App["Unlimitade Storage Next.js app"]
    DB["SQLite file (metadata)"]
    BotAPI["Telegram Bot API"]
    MTProto["Telegram MTProto servers"]
    Widget["Telegram Login Widget script"]
    Channel["Private Telegram channel (file messages)"]

    User -->|"HTTPS pages and API"| App
    User -->|"loads widget script"| Widget
    App -->|"Prisma and LibSQL"| DB
    App -->|"HTTPS, bot token"| BotAPI
    App -->|"MTProto client, files over 50 MB"| MTProto
    BotAPI --> Channel
    MTProto --> Channel
```

## Scope

In scope: the Next.js app in `unlimitade-storage/`, its API routes, its database schema and its Telegram integration.

Out of scope: the Telegram platform, the hosting provider, the user's own Telegram account and channel, and the `Obsidian Vault/` notes in the repository root.
