# 5. Building block view

This section shows the parts of the system and what each one is responsible for. The structure diagrams are in [C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

## Level 1: whole system

The system is one Next.js app ([Next.js App container](../03-c4-model/02-container.md)) and one metadata database. Inside the app, the building blocks are:

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Pages and layouts | Route screens: login, Drive, Photos, Favorites, Search. | `unlimitade-storage/src/app` |
| UI components | Grid, cards, preview, dialogs, layout shell, shadcn UI primitives. | `unlimitade-storage/src/components` |
| Client hooks and upload store | SWR data hooks, XHR upload hook, Zustand upload progress store. | `unlimitade-storage/src/hooks`, `unlimitade-storage/src/stores/upload-store.ts` |
| API route handlers | HTTP endpoints for auth, files, folders and search. | `unlimitade-storage/src/app/api` |
| Auth library | Telegram data check, session cookie configuration, current user lookup. | `unlimitade-storage/src/lib/auth` |
| Telegram library | Bot API client, MTProto client, upload and download helpers. | `unlimitade-storage/src/lib/telegram` |
| Thumbnail library | Thumbnail resize to WebP and image dimensions. | `unlimitade-storage/src/lib/thumbnails.ts` |
| Database client | Prisma client with the LibSQL adapter. | `unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/prisma` |
| Request middleware | Redirects requests without a session cookie to the login page. | `unlimitade-storage/src/middleware.ts` |
| Rate limiter | Per-user upload counter, in memory. | `unlimitade-storage/src/lib/rate-limit.ts` |

## Level 2: API routes

| Route (under `/api`) | Methods | Responsibility | Source path |
|----------------------|---------|----------------|-------------|
| `auth/telegram` | POST | Check the Telegram login data, upsert the user, set the session. | `unlimitade-storage/src/app/api/auth/telegram/route.ts` |
| `auth/dev` | POST | Dev login as a fixed dev user. Returns 403 outside development. | `unlimitade-storage/src/app/api/auth/dev/route.ts` |
| `auth/session` | GET, DELETE | Read the current user, or destroy the session (sign out). | `unlimitade-storage/src/app/api/auth/session/route.ts` |
| `files` | GET, POST | List the files and folders of a folder, the photos or the favorites. Upload a file. | `unlimitade-storage/src/app/api/files/route.ts` |
| `files/[fileId]` | GET, PATCH, DELETE | Read, update (name, folder, favourite, tags) or delete a file. | `unlimitade-storage/src/app/api/files/[fileId]/route.ts` |
| `files/[fileId]/download` | GET | Stream the file as an attachment. | `unlimitade-storage/src/app/api/files/[fileId]/download/route.ts` |
| `files/[fileId]/thumbnail` | GET | Stream the thumbnail as WebP. | `unlimitade-storage/src/app/api/files/[fileId]/thumbnail/route.ts` |
| `folders` | GET, POST | List child folders of a parent, create a folder. | `unlimitade-storage/src/app/api/folders/route.ts` |
| `folders/[folderId]` | PATCH, DELETE | Rename or move a folder, or delete it and move its contents to the parent. | `unlimitade-storage/src/app/api/folders/[folderId]/route.ts` |
| `search` | GET | Search files by name, type and date. Returns up to 100 files. | `unlimitade-storage/src/app/api/search/route.ts` |

## Level 2: Telegram library

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| Bot client | Creates the grammY bot from `BOT_TOKEN` and exposes `CHANNEL_ID`. | `unlimitade-storage/src/lib/telegram/bot.ts` |
| Upload | Chooses the Bot API (up to 50 MB) or MTProto, and returns the file ID and message ID. | `unlimitade-storage/src/lib/telegram/upload.ts` |
| MTProto client | Starts the `telegram` client from the API ID, hash and session string. | `unlimitade-storage/src/lib/telegram/mtproto.ts` |
| Download | Gets the file path through the Bot API and returns the body stream. | `unlimitade-storage/src/lib/telegram/download.ts` |

## Level 2: pages and client

| Area | Responsibility | Source path |
|------|----------------|-------------|
| Drive | Folder view, breadcrumbs, create folder, rename, move, delete. | `unlimitade-storage/src/app/drive` |
| Photos | Gallery of images and videos, grouped by date. | `unlimitade-storage/src/app/photos/page.tsx` |
| Favorites and search | Starred files and filtered search. | `unlimitade-storage/src/app/favorites`, `unlimitade-storage/src/app/search` |
| Files components | Grid, cards, preview, folder dialog, file icon. | `unlimitade-storage/src/components/files` |
| Upload components | Drop zone and floating progress panel. | `unlimitade-storage/src/components/upload` |

## Important interfaces between blocks

- **Route handler to Telegram library:** `uploadFile(buffer, name, mimeType)` returns `{ telegramFileId, telegramMessageId }`. `downloadFile(telegramFileId, size)` returns a byte stream (`unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/telegram/download.ts`).
- **Route handler to database:** the Prisma client from `unlimitade-storage/src/lib/db.ts`, with every query filtered by `userId`.
- **Client to API:** JSON over HTTP. SWR keys are the API URLs (`unlimitade-storage/src/hooks/use-files.ts`).

Every source path above exists in the repository.
