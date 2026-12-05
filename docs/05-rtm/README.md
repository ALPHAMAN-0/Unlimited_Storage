# Requirements traceability matrix

**Last updated:** 2026-12-06. Traced against commit `2248334`.

The requirements come from three places: the README (Features, Technical Features, Security, User Manual, Roadmap), the planned phases in `unlimitade-storage/PLAN.md` (only items the code shows are listed here), and behaviour the code clearly implements, marked `Inferred from code`. The repository has no issues and no separate requirements document. Nothing in this matrix was run. Status describes the code. There are no automated tests.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The user signs in with the Telegram Login Widget. | `README.md` (Technical Features) | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/components/auth/telegram-login.tsx`, `unlimitade-storage/src/app/api/auth/telegram/route.ts`, `unlimitade-storage/src/lib/auth/validate.ts` | None (no automated test) | Implemented |
| FR-02 | A dev login is available in development only. | `README.md` (User Manual, Login) | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/components/auth/dev-login.tsx`, `unlimitade-storage/src/app/api/auth/dev/route.ts` | None (no automated test) | Implemented |
| FR-03 | The user creates folders, including nested folders. | `README.md` (Core Features) | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/folders/route.ts`, `unlimitade-storage/src/components/files/create-folder-dialog.tsx` | None (no automated test) | Implemented |
| FR-04 | The user renames, moves and deletes folders. Deleting a folder moves its contents to the parent folder. | `README.md` (Core Features) | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/folders/[folderId]/route.ts` | None (no automated test) | Partial |
| FR-05 | The user uploads files by drag and drop or the file picker, with progress shown. | `README.md` (Core Features, Technical Features) | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-swr-and-zustand-client-state.md) | `unlimitade-storage/src/components/upload/drop-zone.tsx`, `unlimitade-storage/src/hooks/use-upload.ts`, `unlimitade-storage/src/components/upload/upload-progress.tsx`, `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented |
| FR-06 | The user uploads files up to 2 GB. Files over 50 MB go through MTProto. | `README.md` (Technical Features, User Manual) | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-store-file-bytes-in-telegram-channel.md), [ADR-0007](../04-adr/0007-split-upload-path-at-50-mb.md) | `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/telegram/mtproto.ts` | None (no automated test) | Implemented |
| FR-07 | Images get a thumbnail of at most 400 by 400 pixels, in WebP. | `README.md` (Core Features) | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `unlimitade-storage/src/lib/thumbnails.ts`, `unlimitade-storage/src/app/api/files/[fileId]/thumbnail/route.ts` | None (no automated test) | Implemented |
| FR-08 | The user downloads a file. | `README.md` (User Manual) | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-store-file-bytes-in-telegram-channel.md) | `unlimitade-storage/src/app/api/files/[fileId]/download/route.ts`, `unlimitade-storage/src/lib/telegram/download.ts` | None (no automated test) | Partial |
| FR-09 | The user renames, moves and favourites a file. | `README.md` (Core Features) | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/files/[fileId]/route.ts` | None (no automated test) | Partial |
| FR-10 | The user deletes a file. The file is removed from the database, and its messages are removed from the channel. | `README.md` (User Manual) | [§6](../02-arc42/06-runtime-view.md) | `unlimitade-storage/src/app/api/files/[fileId]/route.ts` | None (no automated test) | Implemented |
| FR-11 | The user opens images and videos in a full-screen preview, with arrow-key navigation. | `README.md` (Core Features) | [§5](../02-arc42/05-building-block-view.md) | `unlimitade-storage/src/components/files/file-preview.tsx` | None (no automated test) | Implemented |
| FR-12 | The Photos view shows images and videos grouped by date. | `README.md` (Core Features) | [§5](../02-arc42/05-building-block-view.md) | `unlimitade-storage/src/app/photos/page.tsx`, `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Partial |
| FR-13 | The Favorites view lists starred files. | `README.md` (Core Features) | [§5](../02-arc42/05-building-block-view.md) | `unlimitade-storage/src/app/favorites/page.tsx`, `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented |
| FR-14 | The user searches files by name, with type and date filters. | `README.md` (Core Features) | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/search/route.ts`, `unlimitade-storage/src/app/search/page.tsx` | None (no automated test) | Implemented |
| FR-15 | The user tags files. | `README.md` (Roadmap, "File tagging and labels") | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/files/[fileId]/route.ts`, `unlimitade-storage/prisma/schema.prisma` | None (no automated test) | Partial |
| FR-16 | The user switches between light and dark themes. | `README.md` (Technical Features) | [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/components/layout/theme-toggle.tsx` | None (no automated test) | Implemented |
| FR-17 | Breadcrumbs show the path of the current folder. | `README.md` (User Manual, My Drive) | [§5](../02-arc42/05-building-block-view.md) | `unlimitade-storage/src/components/layout/breadcrumbs.tsx`, `unlimitade-storage/src/app/drive/[folderId]/page.tsx` | None (no automated test) | Partial |
| FR-18 | The Drive view lists the files and folders in the current folder. | `README.md` (User Manual, My Drive) | [§5](../02-arc42/05-building-block-view.md), [ADR-0006](../04-adr/0006-swr-and-zustand-client-state.md) | `unlimitade-storage/src/app/drive/page.tsx`, `unlimitade-storage/src/app/drive/[folderId]/page.tsx`, `unlimitade-storage/src/hooks/use-files.ts` | None (no automated test) | Implemented |
| FR-19 | The user signs out, which destroys the session. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/auth/session/route.ts`, `unlimitade-storage/src/components/layout/sidebar.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Telegram login data is checked with HMAC-SHA256 and must be at most one day old. | `README.md` (Security) | [§8](../02-arc42/08-crosscutting-concepts.md), [QS-02](../02-arc42/10-quality-requirements.md), [ADR-0005](../04-adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/lib/auth/validate.ts` | None (no automated test) | Implemented |
| NFR-02 | The session cookie is encrypted, HTTP only, SameSite Lax, valid for 30 days, and secure in production. | `README.md` (Security) | [§8](../02-arc42/08-crosscutting-concepts.md), [QS-03](../02-arc42/10-quality-requirements.md), [ADR-0005](../04-adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/lib/auth/session.ts` | None (no automated test) | Partial |
| NFR-03 | Every file and folder query is limited to the signed-in user. | `README.md` (Security) | [§8](../02-arc42/08-crosscutting-concepts.md), [QS-01](../02-arc42/10-quality-requirements.md) | `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/app/api/files/[fileId]/route.ts`, `unlimitade-storage/src/app/api/folders/[folderId]/route.ts`, `unlimitade-storage/src/app/api/search/route.ts` | None (no automated test) | Partial |
| NFR-04 | Uploads are limited to 30 per user per minute. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [QS-06](../02-arc42/10-quality-requirements.md) | `unlimitade-storage/src/lib/rate-limit.ts`, `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented |
| NFR-05 | File names and MIME types are cleaned before they are stored. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented |
| NFR-06 | The dev login route is not available outside development. | `README.md` (User Manual, Login) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/app/api/auth/dev/route.ts`, `unlimitade-storage/src/components/auth/dev-login.tsx` | None (no automated test) | Implemented |
| NFR-07 | Secrets come from environment variables. Real env files are git-ignored. | `README.md` (Getting Started) | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/.env.example`, `unlimitade-storage/.gitignore`, `unlimitade-storage/src/lib/telegram/bot.ts` | None (no automated test) | Implemented |
| NFR-08 | The app can run on Vercel or a Node host, with a hosted database before production. | `README.md` (Deployment, Production Checklist) | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-sqlite-prisma-libsql-metadata.md) | `unlimitade-storage/package.json`, `unlimitade-storage/src/lib/db.ts` | None (no automated test) | Partial |
| NFR-09 | Changes are checked by automated tests before release. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [QS-09](../02-arc42/10-quality-requirements.md) | `unlimitade-storage/package.json` (lint script only) | None (no automated test) | Not implemented |
| NFR-10 | The layout works on desktop and mobile browsers. | `README.md` (Technical Features, Responsive UI) | [§5](../02-arc42/05-building-block-view.md) | `unlimitade-storage/src/app/globals.css`, `unlimitade-storage/src/components/layout/sidebar.tsx` | None (no automated test) | Unverified |
| NFR-11 | Thumbnails are cached by the browser for one year. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [QS-07](../02-arc42/10-quality-requirements.md) | `unlimitade-storage/src/app/api/files/[fileId]/thumbnail/route.ts` | None (no automated test) | Implemented |
| NFR-12 | A failed upload returns an error and saves no database row. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 19 |
| Non-functional requirements (NFR) | 12 |
| Total requirements | 31 |
| Requirements with automated tests | 0 of 31 (0 FR, 0 NFR) |
| Implemented | 20 (13 FR, 7 NFR) |
| Partial | 9 (6 FR, 3 NFR) |
| Not implemented | 1 (NFR-09) |
| Unverified | 1 (NFR-10) |
| Removed | 0 |

## Gaps

### Requirements without automated tests

All 31 requirements have no automated test. The repository has no test files and no test script (see [R7](../02-arc42/11-risks-and-technical-debt.md)).

### Partial or missing requirements

- FR-04, FR-09, NFR-03: ownership is not checked for folder IDs in updates (R4).
- FR-08: downloads above the 20 MB Bot API limit documented in the code may fail (R3).
- FR-12: photo dates are never saved, so the Photos groups use the upload date (R6).
- FR-15: tags have no screen (R15).
- FR-17: breadcrumbs stay empty (R5).
- NFR-02: default session secret when `SESSION_SECRET` is unset (R1).
- NFR-08: fixed local database path (R2).
- NFR-04: the upload counter is per process and resets on restart (R9).
- NFR-09: no automated tests or CI (R7).
- NFR-10: the layout needs a browser check on desktop and mobile. Reading the code cannot confirm it.
- NFR-12: a channel message can remain after a failed database write (R20).

### Documented features missing from the code

These come from the README roadmap. They are not requirements in this matrix, because the README marks them as not done:

- File sharing with links.
- Bulk file operations: select, delete, move.
- Drag and drop to move files between folders.
- Storage analytics dashboard.
- Mobile-optimised PWA.
- Multi-user support with access controls (`PLAN.md` also lists it).
- File versioning.
- Trash or recycle bin.
- File chunking for files over 2 GB (`PLAN.md`, Phase 2 and Storage Strategy 2; not built).

The README's "Not yet" comparison rows are the same features and are not repeated here.
