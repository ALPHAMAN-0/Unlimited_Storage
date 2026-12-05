# C4 Level 1: System context, Unlimitade Storage

This diagram shows the system as one box, the people who use it and the Telegram services it depends on. It is for everyone, including people who have never seen the code.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Stores, finds and downloads files"])
    operator(["<b>Operator</b><br/>[Person]<br/>Creates the bot and channel, runs the app"])
    sys["<b>Unlimitade Storage</b><br/>[Software System]<br/>Organises files in folders and keeps their bytes in Telegram"]
    login["<b>Telegram Login Widget</b><br/>[External System]<br/>Shows the sign-in button and returns signed user data"]
    botapi["<b>Telegram Bot API</b><br/>[External System]<br/>Sends, reads, deletes and downloads channel messages"]
    mtproto["<b>Telegram MTProto Servers</b><br/>[External System]<br/>Accept uploads of files over 50 MB"]
    channel[("<b>Telegram Channel</b><br/>[External System]<br/>Holds the file bytes as messages")]

    user -->|"Uploads, previews and downloads files using<br/>[HTTPS]"| sys
    user -->|"Signs in through<br/>[HTTPS script]"| login
    operator -->|"Configures and runs using<br/>[environment variables, npm scripts]"| sys
    sys -->|"Sends, reads and deletes messages using<br/>[HTTPS, bot token]"| botapi
    sys -->|"Uploads files over 50 MB using<br/>[MTProto]"| mtproto
    botapi -->|"Writes file messages to"| channel
    mtproto -->|"Writes file messages to"| channel

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user,operator c4person
    class sys c4system
    class login,botapi,mtproto,channel c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Web browser | Stores, finds, previews and downloads files. |
| Operator | Person | Terminal, Telegram app | Creates the bot and the private channel, sets the environment variables and runs the app. |
| Unlimitade Storage | Software system | Next.js 16, TypeScript, SQLite | Organises files and folders, and keeps the file bytes in Telegram. |
| Telegram Login Widget | External system | Telegram script | Shows the sign-in button and returns signed user data to the browser. |
| Telegram Bot API | External system | HTTPS | Sends, reads, deletes and downloads channel messages. |
| Telegram MTProto Servers | External system | MTProto (`telegram` package) | Accept uploads of files over 50 MB. |
| Telegram Channel | External system (data store) | Telegram | Holds each file as a document message and each thumbnail as a photo message. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Unlimitade Storage | Uploads, previews and downloads files | HTTPS |
| End user | Telegram Login Widget | Signs in | HTTPS script |
| Operator | Unlimitade Storage | Configures and runs the app | Environment variables, npm scripts |
| Unlimitade Storage | Telegram Bot API | Sends, reads and deletes messages, downloads files | HTTPS, bot token |
| Unlimitade Storage | Telegram MTProto Servers | Uploads files over 50 MB | MTProto |
| Telegram Bot API | Telegram Channel | Writes file messages | Telegram (platform behaviour, inferred) |
| Telegram MTProto Servers | Telegram Channel | Writes file messages | Telegram (platform behaviour, inferred) |

The app's own metadata database is inside the system box and is shown in [Level 2](02-container.md).

**Evidence:** `unlimitade-storage/src/components/auth/telegram-login.tsx`, `unlimitade-storage/src/lib/telegram/bot.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/telegram/mtproto.ts`, `unlimitade-storage/src/lib/telegram/download.ts`.
