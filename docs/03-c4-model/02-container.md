# C4 Level 2: Container, Unlimitade Storage

This diagram zooms into the system box. It shows the two runnable parts of the app, the Next.js App and the Metadata Database, and the external systems they use. It is for technical readers.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    operator(["<b>Operator</b><br/>[Person]"])
    login["<b>Telegram Login Widget</b><br/>[External System]"]
    botapi["<b>Telegram Bot API</b><br/>[External System]"]
    mtproto["<b>Telegram MTProto Servers</b><br/>[External System]"]
    channel[("<b>Telegram Channel</b><br/>[External System: data store]")]

    subgraph boundary ["Unlimitade Storage [Software System]"]
        app["<b>Next.js App</b><br/>[Container: Next.js 16, React 19, TypeScript]<br/>Serves the pages and the JSON API, and calls Telegram"]
        db[("<b>Metadata Database</b><br/>[Container: SQLite file, Prisma, LibSQL]<br/>Users, folders, file metadata, tags")]
    end

    user -->|"Uses pages and API<br/>[HTTPS, JSON]"| app
    user -->|"Loads sign-in script<br/>[HTTPS]"| login
    operator -->|"Configures environment and runs<br/>[npm scripts]"| app
    app -->|"Reads and writes metadata<br/>[Prisma, LibSQL, SQLite file]"| db
    app -->|"Sends, reads, deletes and downloads files<br/>[HTTPS, bot token]"| botapi
    app -->|"Uploads files over 50 MB<br/>[MTProto]"| mtproto
    botapi -->|"Writes file messages to"| channel
    mtproto -->|"Writes file messages to"| channel

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user,operator c4person
    class app,db c4container
    class login,botapi,mtproto,channel c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Web browser | Uses the Drive, Photos, Favorites and Search screens. |
| Operator | Person | Terminal | Sets the environment variables, builds and starts the app. |
| Next.js App | Container | Next.js 16 (App Router), React 19, TypeScript, Node.js | Renders the pages, serves the JSON API, streams downloads, and calls Telegram. |
| Metadata Database | Container (data store) | SQLite file `dev.db`, Prisma 7, LibSQL adapter | Stores users, folders, file metadata, tags and the Telegram IDs. |
| Telegram Login Widget | External system | Telegram script | Shows the sign-in button and returns signed user data. |
| Telegram Bot API | External system | HTTPS, `api.telegram.org` | Sends, reads, deletes and downloads channel messages. |
| Telegram MTProto Servers | External system | MTProto (`telegram` package) | Accept uploads of files over 50 MB. |
| Telegram Channel | External system (data store) | Telegram private channel | Holds the file bytes and thumbnails as messages. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Next.js App | Uses pages and the API | HTTPS, JSON |
| End user | Telegram Login Widget | Loads the sign-in script | HTTPS |
| Operator | Next.js App | Configures and runs the app | npm scripts, environment variables |
| Next.js App | Metadata Database | Reads and writes metadata | Prisma, LibSQL, SQLite file |
| Next.js App | Telegram Bot API | Sends, reads, deletes and downloads files | HTTPS, bot token |
| Next.js App | Telegram MTProto Servers | Uploads files over 50 MB | MTProto |
| Telegram Bot API | Telegram Channel | Writes file messages | Telegram (platform behaviour, inferred) |
| Telegram MTProto Servers | Telegram Channel | Writes file messages | Telegram (platform behaviour, inferred) |

The Next.js App is one process for the pages and the API. The page bundle runs in the browser. [Level 3](03-component.md) shows the parts inside it.

**Evidence:** `unlimitade-storage/src/app`, `unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/prisma/schema.prisma`, `unlimitade-storage/src/lib/telegram/bot.ts`, `unlimitade-storage/src/lib/telegram/mtproto.ts`, `unlimitade-storage/src/components/auth/telegram-login.tsx`.
