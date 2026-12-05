# 8. Crosscutting concepts

This section covers the concepts that apply across the app: authentication, sessions, validation, errors, persistence and configuration.

## Authentication

- Users sign in with the Telegram Login Widget. The browser posts the signed data to `api/auth/telegram` (`unlimitade-storage/src/app/api/auth/telegram/route.ts`).
- The server computes the SHA-256 hash of `BOT_TOKEN` as the key. It runs HMAC-SHA256 over the sorted `key=value` lines and compares the result with the `hash` field (`unlimitade-storage/src/lib/auth/validate.ts`).
- The login data must be at most 86400 seconds (one day) old. The code has no nonce and no replay record beyond this window.
- A successful login upserts a `User` row keyed by Telegram ID, then stores `userId`, `telegramId`, `firstName` and `photoUrl` in the session.
- A dev login creates a fixed user with Telegram ID 1 and the name "Dev User". The route returns 403 unless `NODE_ENV` is `development` (`unlimitade-storage/src/app/api/auth/dev/route.ts`).
- Sign-out calls `DELETE api/auth/session`, which destroys the session (`unlimitade-storage/src/app/api/auth/session/route.ts`, `unlimitade-storage/src/components/layout/sidebar.tsx`).

## Session

- Library: `iron-session`, an encrypted cookie. Configuration is in `unlimitade-storage/src/lib/auth/session.ts`.
- Cookie name `unlimitade-session`. HTTP only, SameSite Lax, 30 days, secure when `NODE_ENV` is `production`.
- The cookie password comes from `SESSION_SECRET`. If that variable is unset, the code falls back to a built-in default string. See [R1](11-risks-and-technical-debt.md).

## Route protection

- `unlimitade-storage/src/middleware.ts` checks only that the session cookie exists. It does not check that the cookie is valid.
- Requests without the cookie are redirected to `/login`. The public paths are `/login` and `/api/auth/telegram`. The matcher also excludes `api/auth`, static files and images. The root path `/` is not redirected.
- The file and folder API routes are not excluded by the matcher. An unauthenticated call to them is redirected to `/login` before the route runs (see [R16](11-risks-and-technical-debt.md)).
- Each API route also calls `getCurrentUser()` and returns 401 JSON when there is no user ID.

## Authorisation and data isolation

- Every file and folder read, update and delete query includes `userId` from the session, for example `findFirst({ where: { id, userId } })`. A user who guesses another user's ID gets 404.
- Gap: the file PATCH route sets `folderId` without checking that the folder belongs to the user. The folder PATCH route sets `parentId` without checking ownership or cycles. See [R4](11-risks-and-technical-debt.md).

## Validation

| Input | Rule | Source |
|-------|------|--------|
| Upload size | Above 2 GB returns 413. Zero bytes returns 400. | `unlimitade-storage/src/app/api/files/route.ts` |
| File name | Slashes and backslashes become underscores. Control characters are removed. Longer than 255 characters is cut, keeping the extension. An empty name becomes `unnamed_file`. | `unlimitade-storage/src/app/api/files/route.ts` |
| MIME type | Must match a type/subtype pattern, otherwise `application/octet-stream`. | `unlimitade-storage/src/app/api/files/route.ts` |
| Folder name | Required string, trimmed. | `unlimitade-storage/src/app/api/folders/route.ts` |
| Search | Returns an empty list when neither `q` nor `type` is set. Returns at most 100 files. Date filters apply to the creation date. | `unlimitade-storage/src/app/api/search/route.ts` |
| PATCH bodies | Fields are copied when present. No schema validation library is used. | `unlimitade-storage/src/app/api/files/[fileId]/route.ts`, `unlimitade-storage/src/app/api/folders/[folderId]/route.ts` |

## Error handling

- Route handlers return JSON with an `error` string and an HTTP status code: 400, 401, 403, 404, 409, 413, 429 or 500.
- Telegram failures during file delete are logged and do not stop the database delete.
- Upload failures return 500 and create no database row. A thumbnail failure saves the file without a thumbnail.
- The folder create route returns 409 when the error text contains "Unique constraint".
- Library helpers return `null` on failure (thumbnail generation, image dimensions).

## Logging

- Errors are written with `console.error` only. No logging library and no log format is defined.

## Persistence

- Prisma models: `User`, `Folder`, `File`, `Tag`, `FileTag` (`unlimitade-storage/prisma/schema.prisma`). See [C4 Level 4](../03-c4-model/04-code.md).
- IDs are CUIDs. File size is stored as `BigInt` and returned to the browser as a string.
- Deleting a user cascades to folders and files. Deleting a file cascades to its tag links. Deleting a folder sets the folder ID of its files to null in the schema, but the folder route moves the files to the parent first.
- Folder delete does not delete files. It moves them and the child folders to the parent folder (`unlimitade-storage/src/app/api/folders/[folderId]/route.ts`).
- Folder names are unique per user, parent and name. Root folders have a null parent, which SQL treats as distinct (see [R13](11-risks-and-technical-debt.md)).
- File content is not in the database. It is in Telegram, identified by `telegramFileId` and `telegramMessageId`.

## Rate limiting

- Uploads are limited to 30 per user per 60 seconds (`unlimitade-storage/src/lib/rate-limit.ts`).
- The counter is a module-level `Map`. It lives in one server process and resets on restart.

## Client data and state

- Data fetching: SWR hooks that use the API URL with a folder query parameter (`unlimitade-storage/src/hooks/use-files.ts`).
- Upload progress: a Zustand store (`unlimitade-storage/src/stores/upload-store.ts`), read by the floating progress panel.
- Session on the client: `unlimitade-storage/src/hooks/use-session.ts`.

## Theming

- `next-themes` provides system-aware light and dark modes (`unlimitade-storage/src/app/layout.tsx`). Toggle components are in `unlimitade-storage/src/components/layout`.

## Internationalisation

Not applicable: the repository has no translation library and no message files. UI text is written in English in the components.

## Configuration

- Environment variables are read at runtime. Names are listed in [section 7](07-deployment-view.md).
- Only the bot username uses the `NEXT_PUBLIC_` prefix, so only that value reaches the browser.
- Env files with real values are git-ignored. The example env file is the only one committed (`unlimitade-storage/.gitignore`).

**Evidence:** `unlimitade-storage/src/middleware.ts`, `unlimitade-storage/src/lib/auth/session.ts`, `unlimitade-storage/src/lib/auth/validate.ts`, `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/app/api/folders/route.ts`, `unlimitade-storage/src/app/api/folders/[folderId]/route.ts`, `unlimitade-storage/src/app/api/search/route.ts`, `unlimitade-storage/src/lib/rate-limit.ts`, `unlimitade-storage/prisma/schema.prisma`.
