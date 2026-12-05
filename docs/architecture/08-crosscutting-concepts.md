# 8. Crosscutting concepts

## Authentication

- Users sign in with the Telegram Login Widget. The browser posts the signed data to the login route (`unlimitade-storage/src/app/api/auth/telegram/route.ts`).
- The server computes a SHA-256 hash of `BOT_TOKEN` as the key. It runs HMAC-SHA256 over the sorted `key=value` lines and compares the result with the `hash` field (`unlimitade-storage/src/lib/auth/validate.ts`).
- The login data must be at most 86400 seconds (one day) old. The code has no nonce or replay check beyond this window.
- A successful login upserts a `User` row keyed by Telegram ID, then stores `userId`, `telegramId`, `firstName` and `photoUrl` in the session.
- A dev login creates a fixed user with Telegram ID 1. The route returns 403 unless `NODE_ENV` is `development` (`unlimitade-storage/src/app/api/auth/dev/route.ts`).
- Logout destroys the session (`unlimitade-storage/src/app/api/auth/session/route.ts`).

## Session

- Library: iron-session, an encrypted cookie. Configuration is in `unlimitade-storage/src/lib/auth/session.ts`.
- Cookie name `unlimitade-session`. HTTP only, SameSite Lax, 30 days, secure in production.
- The password comes from `SESSION_SECRET`. If that variable is unset, the code falls back to a fixed default string. See [risk R1](11-risks-and-technical-debt.md).

## Route protection

- `unlimitade-storage/src/middleware.ts` checks only that the session cookie exists. It does not check that it is valid.
- Requests without the cookie are redirected to the login page. Public paths are the login page and the Telegram login API route.
- Each API route also calls `getCurrentUser()` and returns 401 JSON when there is no user ID. The middleware matcher does not exclude the file API prefix, so an unauthenticated call to a file route is redirected to the login page before the route runs (observed from the matcher and the route code).

## Authorization and data isolation

- Every file and folder query includes `userId` from the session, for example `findFirst({ where: { id, userId } })`. A user who guesses another user's ID gets 404.
- Gap: the file PATCH route sets `folderId` without checking that the folder belongs to the user. The folder PATCH route sets `parentId` without checking ownership or cycles. See [risk R4](11-risks-and-technical-debt.md).

## Validation

| Input | Rule | Source |
|-------|------|--------|
| Upload size | Above 2 GB returns 413. Zero bytes returns 400. | `unlimitade-storage/src/app/api/files/route.ts` |
| File name | Slashes and backslashes become underscores. Control characters are removed. Max 255 characters, keeping the extension. Empty names become `unnamed_file`. | `unlimitade-storage/src/app/api/files/route.ts` |
| MIME type | Must match a type/subtype pattern, otherwise the generic binary type. | `unlimitade-storage/src/app/api/files/route.ts` |
| Folder name | Required string, trimmed. | `unlimitade-storage/src/app/api/folders/route.ts` |
| Search | Returns an empty list when neither `q` nor `type` is set. Max 100 results. | `unlimitade-storage/src/app/api/search/route.ts` |
| PATCH bodies | Fields are copied when present. No schema validation library is used. | `unlimitade-storage/src/app/api/files/[fileId]/route.ts`, `unlimitade-storage/src/app/api/folders/[folderId]/route.ts` |

## Error handling

- Route handlers return JSON with an `error` string and an HTTP status code: 400, 401, 403, 404, 409, 413, 429 or 500.
- Telegram failures during file delete are logged and do not stop the database delete.
- Upload and thumbnail failures are caught. The thumbnail failure saves the file without a thumbnail.
- The folder create route returns 409 when the error text contains "Unique constraint".
- Library helpers return `null` on failure (thumbnails, image dimensions).

## Logging

- Errors are written with `console.error` only. No logging library or log format is defined.

## Persistence

- Prisma models: `User`, `Folder`, `File`, `Tag`, `FileTag` (`unlimitade-storage/prisma/schema.prisma`).
- IDs are CUIDs. File size is stored as `BigInt` and returned to the browser as a string.
- Deleting a user cascades to folders and files. The schema sets a file's folder to null when the folder is deleted, but the folder route moves the files first. Deleting a file cascades to tags.
- Folder delete does not delete files. It moves them and child folders to the parent folder (`unlimitade-storage/src/app/api/folders/[folderId]/route.ts`).
- File content is not in the database. It is in Telegram, identified by `telegramFileId` and `telegramMessageId`.

## Rate limiting

- Uploads are limited to 30 per user per 60 seconds (`unlimitade-storage/src/lib/rate-limit.ts`).
- The counter is a module-level `Map`. It lives in one server process and resets on restart.

## Client data and state

- Data fetching: SWR hooks that use the file list URL with a folder query parameter (`unlimitade-storage/src/hooks/use-files.ts`).
- Upload progress: a Zustand store (`unlimitade-storage/src/stores/upload-store.ts`), read by the floating progress panel.
- Session on the client: `unlimitade-storage/src/hooks/use-session.ts`.

## Theming

- `next-themes` provides system-aware light and dark modes. Toggle components are in `unlimitade-storage/src/components/layout`.

## Internationalisation

Not applicable: the repository has no translation library and no message files. UI text is written in English in the components.

## Configuration

- Environment variables are read at runtime. Names are listed in [section 7](07-deployment-view.md).
- Variables with the `NEXT_PUBLIC_` prefix are visible to the browser. Only the bot username uses this prefix.
- Env files with real values are git-ignored. The example env file is the only one committed (`unlimitade-storage/.gitignore`).
