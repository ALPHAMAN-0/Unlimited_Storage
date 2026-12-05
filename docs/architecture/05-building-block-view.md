# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    Pages["Pages and layouts"]
    Components["UI components"]
    Hooks["Hooks and upload store"]
    API["API route handlers"]
    Auth["Auth library"]
    Telegram["Telegram integration"]
    Thumbs["Thumbnail library"]
    Data["Database client"]
    Middleware["Request middleware"]

    Middleware --> Pages
    Middleware --> API
    Pages --> Components
    Pages --> Hooks
    Components --> Hooks
    Hooks --> API
    API --> Auth
    API --> Telegram
    API --> Thumbs
    API --> Data
    Auth --> Data
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Pages and layouts | Route screens: login, drive, photos, favorites, search. | `unlimitade-storage/src/app` |
| UI components | Grid, cards, preview, dialogs, layout shell, shadcn UI primitives. | `unlimitade-storage/src/components` |
| Hooks and upload store | SWR data hooks, XHR upload hook, Zustand upload progress store. | `unlimitade-storage/src/hooks`, `unlimitade-storage/src/stores/upload-store.ts` |
| API route handlers | HTTP endpoints for auth, files, folders and search. | `unlimitade-storage/src/app/api` |
| Auth library | Telegram data check, session cookie configuration, current user lookup. | `unlimitade-storage/src/lib/auth` |
| Telegram integration | Bot API client, MTProto client, upload and download helpers. | `unlimitade-storage/src/lib/telegram` |
| Thumbnail library | Thumbnail resize, image dimensions. | `unlimitade-storage/src/lib/thumbnails.ts` |
| Database client | Prisma client with the LibSQL adapter. | `unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/prisma` |
| Request middleware | Redirects requests without a session cookie to the login page. | `unlimitade-storage/src/middleware.ts` |
| Rate limiter | Per-user upload counter, in memory. | `unlimitade-storage/src/lib/rate-limit.ts` |

## Level 2: API routes

```mermaid
flowchart LR
    Auth["Auth routes"]
    Files["File routes"]
    Folders["Folder routes"]
    Search["Search route"]
    Lib["Shared libraries"]

    Auth --> Lib
    Files --> Lib
    Folders --> Lib
    Search --> Lib
```

| Route (under the app's API prefix) | Methods | Responsibility | Source path |
|-------|---------|----------------|-------------|
| Auth Telegram (auth telegram) | POST | Check Telegram login data, upsert user, set session. | `unlimitade-storage/src/app/api/auth/telegram/route.ts` |
| Auth dev (auth dev) | POST | Dev login as a fixed dev user. Returns 403 outside development. | `unlimitade-storage/src/app/api/auth/dev/route.ts` |
| Auth session (auth session) | GET, DELETE | Read the current user, or destroy the session. | `unlimitade-storage/src/app/api/auth/session/route.ts` |
| Files (files) | GET, POST | List folder contents, photos or favorites. Upload a file. | `unlimitade-storage/src/app/api/files/route.ts` |
| File by ID (files, one file ID) | GET, PATCH, DELETE | Read, update (name, folder, favourite, tags) or delete a file. | `unlimitade-storage/src/app/api/files/[fileId]/route.ts` |
| File download (files, download) | GET | Stream the file as an attachment. | `unlimitade-storage/src/app/api/files/[fileId]/download/route.ts` |
| File thumbnail (files, thumbnail) | GET | Stream the thumbnail as WebP. | `unlimitade-storage/src/app/api/files/[fileId]/thumbnail/route.ts` |
| Folders (folders) | GET, POST | List child folders, create a folder. | `unlimitade-storage/src/app/api/folders/route.ts` |
| Folder by ID (folders, one folder ID) | PATCH, DELETE | Rename or move a folder, delete it and move its contents up. | `unlimitade-storage/src/app/api/folders/[folderId]/route.ts` |
| Search (search) | GET | Search files by name, type and date. Returns up to 100 files. | `unlimitade-storage/src/app/api/search/route.ts` |

## Level 2: Telegram integration

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| Bot client | Creates the grammY bot from `BOT_TOKEN` and exposes `CHANNEL_ID`. | `unlimitade-storage/src/lib/telegram/bot.ts` |
| Upload | Chooses Bot API (up to 50 MB) or MTProto, returns file ID and message ID. | `unlimitade-storage/src/lib/telegram/upload.ts` |
| MTProto client | Starts the `telegram` client from the API ID, hash and session string. | `unlimitade-storage/src/lib/telegram/mtproto.ts` |
| Download | Gets the file path through the Bot API and returns the body stream. | `unlimitade-storage/src/lib/telegram/download.ts` |

## Level 2: pages and client

| Area | Responsibility | Source path |
|------|----------------|-------------|
| Drive | Folder view, breadcrumbs, create folder, rename, move, delete. | `unlimitade-storage/src/app/drive` |
| Photos | Gallery grouped by date. | `unlimitade-storage/src/app/photos/page.tsx` |
| Favorites and search | Starred files and filtered search. | `unlimitade-storage/src/app/favorites`, `unlimitade-storage/src/app/search` |
| Files components | Grid, cards, preview, folder dialog, file icon. | `unlimitade-storage/src/components/files` |
| Upload components | Drop zone and floating progress panel. | `unlimitade-storage/src/components/upload` |
