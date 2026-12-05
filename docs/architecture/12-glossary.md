# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| ADR | Architecture Decision Record. A short file that records one decision, its context and its consequences. See [adr/](../adr/README.md). |
| arc42 | The architecture documentation template with 12 sections. This folder follows it. |
| Bot API | Telegram's HTTP API for bots. Used here to send, read and delete channel messages, and to download files up to the size limit in the code comment. |
| Bot token | The secret from BotFather that authorises the bot. Read from `BOT_TOKEN`. Never write its value in docs. |
| Channel | A private Telegram channel where the bot posts the file messages. Its ID is `CHANNEL_ID`. |
| Caption | The text of a channel message. The app puts the file name in the caption of each file message and `thumbnail:` plus the name on thumbnail messages. |
| cuid | Collision-resistant unique ID format used for primary keys in the Prisma schema. |
| Dev login | A sign-in route that creates a fixed dev user. It works only when `NODE_ENV` is `development`. |
| file_id | Telegram's ID for an uploaded file. Stored as `telegramFileId` (and `thumbnailFileId` for thumbnails). Used to download. |
| message_id | Telegram's ID for a channel message. Stored as `telegramMessageId`. Used to delete. |
| grammY | The TypeScript library for the Bot API, used through `grammy` in `unlimitade-storage/src/lib/telegram/bot.ts`. |
| HMAC-SHA256 | A keyed hash. Used to check that Telegram login data was signed with the bot token. |
| iron-session | A library that stores session data in an encrypted cookie. |
| LibSQL | The SQLite-compatible client library, used through the libsql client package and the Prisma libsql adapter. |
| Login Widget | The Telegram script that shows a "Log in with Telegram" button and returns signed user data. |
| MTProto | Telegram's full client protocol. Used here through the `telegram` npm package for files over 50 MB. |
| MIME type | The content type of a file, such as an image type or a PDF type. Checked and reset to a generic type if the format is wrong. |
| Prisma | The database toolkit. Holds the schema, generates the client and runs migrations. |
| RTM | Requirements traceability matrix. Links each requirement to its design, code and tests. See [the matrix](../requirements/traceability-matrix.md). |
| SWR | A React hook library for fetching and caching data. |
| Thumbnail | A 400 by 400 pixel WebP image made from an uploaded image. Stored as a separate channel message. |
| Zustand | A small state store library. Holds upload progress for the UI. |
| App Router | The Next.js file-based router under `unlimitade-storage/src/app`. |
| Mermaid | A text format for diagrams. Used in these docs; GitHub renders it. |
