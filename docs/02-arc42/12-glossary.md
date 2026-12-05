# 12. Glossary

Terms are sorted alphabetically. Each one is used with the meaning given here in the code and in these docs.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short file that records one decision, its context and its consequences. See [04-adr](../04-adr/README.md). |
| App Router | The Next.js file-based router under `unlimitade-storage/src/app`. |
| arc42 | The architecture documentation template with 12 sections. This folder follows it. |
| Bot API | Telegram's HTTP API for bots. Used here to send, read and delete channel messages, and to download files (documented in the code up to 20 MB). |
| Bot token | The secret from BotFather that authorises the bot. Read from `BOT_TOKEN`. Its value is never written in docs. |
| Caption | The text of a channel message. The app puts the file name in the caption of each file message, and `thumbnail:` plus the file name on thumbnail messages. |
| Channel | The private Telegram channel where the bot posts the file messages. Its ID is read from `CHANNEL_ID`. |
| C4 model | A set of architecture diagrams at four zoom levels (context, container, component, code). See [03-c4-model](../03-c4-model/README.md). |
| cuid | Collision-resistant unique ID format used for primary keys in the Prisma schema. |
| Dev login | A sign-in route that creates a fixed dev user. It works only when `NODE_ENV` is `development`. |
| file_id | Telegram's ID for an uploaded file. Stored as `telegramFileId` (and `thumbnailFileId` for thumbnails). Used to download. |
| grammY | The TypeScript library for the Bot API, used through the `grammy` package in `unlimitade-storage/src/lib/telegram/bot.ts`. |
| HMAC-SHA256 | A keyed hash. Used to check that Telegram login data was signed with the bot token. |
| iron-session | A library that stores session data in an encrypted cookie. |
| LibSQL | The SQLite-compatible client library, used through `@libsql/client` and the Prisma LibSQL adapter. |
| Login Widget | The Telegram script that shows a "Log in with Telegram" button and returns signed user data. |
| message_id | Telegram's ID for a channel message. Stored as `telegramMessageId`. Used to delete. |
| MIME type | The content type of a file, such as an image type or a PDF type. Checked and reset to a generic type if the format is wrong. |
| Mermaid | A text format for diagrams. Used in these docs. GitHub renders it. |
| MTProto | Telegram's full client protocol. Used here through the `telegram` npm package for files over 50 MB. |
| Prisma | The database toolkit. Holds the schema, generates the client and runs migrations. |
| RTM | Requirements traceability matrix. Links each requirement to its design, code and tests. See [05-rtm](../05-rtm/README.md). |
| SWR | A React hook library for fetching and caching data. |
| Thumbnail | An image of at most 400 by 400 pixels in WebP, made from an uploaded image. Stored as a separate channel message. |
| Zustand | A small state store library. Holds the upload progress for the UI. |
