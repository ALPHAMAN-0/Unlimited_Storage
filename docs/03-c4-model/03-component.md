# C4 Level 3: Component, Next.js App

This diagram zooms into the Next.js App. The app is one container, so it has one component diagram. It is for developers.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    botapi["<b>Telegram Bot API</b><br/>[External System]"]
    mtproto["<b>Telegram MTProto Servers</b><br/>[External System]"]
    channel[("<b>Telegram Channel</b><br/>[External System: data store]")]
    db[("<b>Metadata Database</b><br/>[Container: SQLite, Prisma, LibSQL]")]

    subgraph boundary ["Next.js App [Container: Next.js 16, React 19, TypeScript]"]
        mw["<b>Request Middleware</b><br/>[Component: Next.js middleware]<br/>Redirects requests without a session cookie"]
        pages["<b>Pages and Layouts</b><br/>[Component: React Server and Client Components]<br/>Drive, Photos, Favorites, Search, Login"]
        ui["<b>UI Components</b><br/>[Component: React, shadcn-style primitives]<br/>Grid, cards, preview, dialogs, upload panel"]
        client["<b>Client Hooks and Upload Store</b><br/>[Component: SWR, XHR, Zustand]<br/>Fetches lists, uploads files, tracks progress"]
        api["<b>API Route Handlers</b><br/>[Component: Next.js route handlers]<br/>JSON endpoints for auth, files, folders and search"]
        auth["<b>Auth Library</b><br/>[Component: iron-session, crypto]<br/>Checks Telegram login data, manages the session"]
        tg["<b>Telegram Library</b><br/>[Component: grammY, telegram package]<br/>Uploads, downloads and deletes channel messages"]
        thumbs["<b>Thumbnail Library</b><br/>[Component: sharp]<br/>Makes 400 by 400 WebP thumbnails and reads image size"]
        dbc["<b>Database Client</b><br/>[Component: Prisma client with LibSQL adapter]<br/>Single client for all queries"]
        rl["<b>Rate Limiter</b><br/>[Component: in-memory map]<br/>Allows 30 uploads per user per minute"]
    end

    user -->|"Requests pages and API<br/>[HTTPS]"| mw
    mw -->|"Passes requests with a session cookie to"| pages
    pages -->|"Uses"| client
    ui -->|"Reads and updates state through"| client
    pages -->|"Renders"| ui
    client -->|"Calls JSON endpoints<br/>[HTTPS, JSON]"| api
    api -->|"Verifies login data and reads the session with"| auth
    api -->|"Uploads, downloads and deletes through"| tg
    api -->|"Makes thumbnails with"| thumbs
    api -->|"Checks upload limit with"| rl
    api -->|"Reads and writes metadata through"| dbc
    auth -->|"Creates and finds users through"| dbc
    dbc -->|"Reads and writes<br/>[SQL via LibSQL]"| db
    tg -->|"Sends, reads, deletes and downloads<br/>[HTTPS, bot token]"| botapi
    tg -->|"Uploads files over 50 MB<br/>[MTProto]"| mtproto
    botapi -->|"Writes file messages to"| channel
    mtproto -->|"Writes file messages to"| channel

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class user c4person
    class db c4container
    class botapi,mtproto,channel c4external
    class mw,pages,ui,client,api,auth,tg,thumbs,dbc,rl c4component
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Request Middleware | Component | Next.js middleware | Redirects requests without a session cookie to `/login`. | `unlimitade-storage/src/middleware.ts` |
| Pages and Layouts | Component | React (App Router) | Route screens: login, Drive, Photos, Favorites, Search. | `unlimitade-storage/src/app` |
| UI Components | Component | React, shadcn-style primitives | Grid, cards, preview, folder dialog, layout shell, upload panel. | `unlimitade-storage/src/components` |
| Client Hooks and Upload Store | Component | SWR, XHR, Zustand | Fetches lists with SWR, uploads with XHR, keeps upload progress. | `unlimitade-storage/src/hooks`, `unlimitade-storage/src/stores/upload-store.ts` |
| API Route Handlers | Component | Next.js route handlers | JSON endpoints for auth, files, folders and search. | `unlimitade-storage/src/app/api` |
| Auth Library | Component | iron-session, Node crypto | Checks the Telegram login HMAC and age, reads and writes the session. | `unlimitade-storage/src/lib/auth` |
| Telegram Library | Component | grammY, `telegram` package | Upload (Bot API or MTProto), download and message deletion. | `unlimitade-storage/src/lib/telegram` |
| Thumbnail Library | Component | sharp | Makes 400 by 400 WebP thumbnails and reads image dimensions. | `unlimitade-storage/src/lib/thumbnails.ts` |
| Database Client | Component | Prisma client, LibSQL adapter | The one database client used by every route and the auth library. | `unlimitade-storage/src/lib/db.ts` |
| Rate Limiter | Component | In-memory `Map` | Counts uploads per user per 60 seconds. | `unlimitade-storage/src/lib/rate-limit.ts` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Request Middleware | Pages and Layouts | Lets requests with a session cookie through | Next.js middleware |
| Pages and Layouts | Client Hooks and Upload Store | Uses hooks for lists and uploads | React hooks |
| Client Hooks and Upload Store | API Route Handlers | Calls the JSON endpoints | HTTPS, JSON |
| API Route Handlers | Auth Library | Verifies login data and reads the session | Function calls |
| API Route Handlers | Telegram Library | Uploads, downloads and deletes messages | Function calls |
| API Route Handlers | Thumbnail Library | Makes thumbnails | Function calls |
| API Route Handlers | Rate Limiter | Checks the upload limit | Function call |
| API Route Handlers | Database Client | Reads and writes metadata | Prisma |
| Auth Library | Database Client | Upserts the user on login | Prisma |
| Database Client | Metadata Database | Runs SQL | SQL via LibSQL |
| Telegram Library | Telegram Bot API | Sends, reads, deletes and downloads | HTTPS, bot token |
| Telegram Library | Telegram MTProto Servers | Uploads files over 50 MB | MTProto |

## Container detail: the API route handlers

| Route | Methods | Uses |
|-------|---------|------|
| `auth/telegram` | POST | Auth Library, Database Client |
| `auth/dev` | POST | Session, Database Client (development only) |
| `auth/session` | GET, DELETE | Auth Library |
| `files` | GET, POST | Auth Library, Rate Limiter, Telegram Library, Thumbnail Library, Database Client |
| `files/[fileId]` | GET, PATCH, DELETE | Auth Library, Telegram Library (delete), Database Client |
| `files/[fileId]/download` | GET | Telegram Library (download), Database Client |
| `files/[fileId]/thumbnail` | GET | Telegram Library (Bot API), Database Client |
| `folders` | GET, POST | Auth Library, Database Client |
| `folders/[folderId]` | PATCH, DELETE | Auth Library, Database Client |
| `search` | GET | Auth Library, Database Client |

**Evidence:** `unlimitade-storage/src/middleware.ts`, `unlimitade-storage/src/app/api`, `unlimitade-storage/src/lib/auth`, `unlimitade-storage/src/lib/telegram`, `unlimitade-storage/src/lib/thumbnails.ts`, `unlimitade-storage/src/lib/rate-limit.ts`, `unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/src/hooks`, `unlimitade-storage/src/stores/upload-store.ts`.
