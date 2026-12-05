# Requirements traceability matrix

**Last updated:** 2026-12-05

## Sources

Requirements come from three places:

- `README.md` in the repository root, in the Features, Security and User Manual sections.
- `unlimitade-storage/PLAN.md` for the planned phases. Only items the code shows are listed as requirements.
- Inferred from code, where the code has behaviour the README does not state. These rows are marked `Inferred from code`.

There are no issues in the repository and no separate requirements document.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code path exists and static reading shows it does what the requirement says. No automated test. |
| Partial | The code exists, but part of the requirement is missing or has a known gap. The gap is named in the row or in the Gaps list. |
| Not implemented | The requirement is described, but the code does not have it. |
| Unverified | Static reading cannot tell whether the requirement is met. |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The user signs in with the Telegram Login Widget. | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/components/auth/telegram-login.tsx`, `unlimitade-storage/src/app/api/auth/telegram/route.ts`, `unlimitade-storage/src/lib/auth/validate.ts` | None (no automated test) | Implemented |
| FR-02 | A dev login is available in development only. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/components/auth/dev-login.tsx`, `unlimitade-storage/src/app/api/auth/dev/route.ts` | None (no automated test) | Implemented |
| FR-03 | The user creates folders, including nested folders. | `README.md` | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/folders/route.ts`, `unlimitade-storage/src/components/files/create-folder-dialog.tsx` | None (no automated test) | Implemented |
| FR-04 | The user renames, moves and deletes folders. Deleting a folder moves its contents to the parent folder (inferred from code). | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `unlimitade-storage/src/app/api/folders/[folderId]/route.ts` | None (no automated test) | Partial (moves do not check ownership, see R4) |
| FR-05 | The user uploads files by drag and drop or the file picker, with progress shown. | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-swr-and-zustand-client-state.md) | `unlimitade-storage/src/components/upload/drop-zone.tsx`, `unlimitade-storage/src/hooks/use-upload.ts`, `unlimitade-storage/src/components/upload/upload-progress.tsx`, `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented |
| FR-06 | The user uploads files up to 2 GB. Files over 50 MB go through MTProto. | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-store-file-bytes-in-telegram-channel.md) | `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/telegram/mtproto.ts` | None (no automated test) | Implemented |
| FR-07 | Images get a thumbnail of at most 400 by 400 pixels, in WebP. | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `unlimitade-storage/src/lib/thumbnails.ts`, `unlimitade-storage/src/app/api/files/[fileId]/thumbnail/route.ts` | None (no automated test) | Implemented |
| FR-08 | The user downloads a file. | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-store-file-bytes-in-telegram-channel.md) | `unlimitade-storage/src/app/api/files/[fileId]/download/route.ts`, `unlimitade-storage/src/lib/telegram/download.ts` | None (no automated test) | Partial (Bot API download, documented as up to 20 MB in code, see R3) |
| FR-09 | The user renames, moves and favourites a file. | `README.md` | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/files/[fileId]/route.ts` | None (no automated test) | Partial (target folder is not checked for ownership, see R4) |
| FR-10 | The user deletes a file. The file is removed from the database and its messages are removed from the channel. | `README.md` | [§6](../architecture/06-runtime-view.md) | `unlimitade-storage/src/app/api/files/[fileId]/route.ts` | None (no automated test) | Implemented |
| FR-11 | The user opens images and videos in a full-screen preview, with arrow-key navigation. | `README.md` | [§5](../architecture/05-building-block-view.md) | `unlimitade-storage/src/components/files/file-preview.tsx` | None (no automated test) | Implemented |
| FR-12 | The Photos view shows images and videos grouped by date. | `README.md` | [§5](../architecture/05-building-block-view.md) | `unlimitade-storage/src/app/photos/page.tsx`, `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Partial (photo dates are never saved, so groups use the upload date, see R6) |
| FR-13 | The Favorites view lists starred files. | `README.md` | [§5](../architecture/05-building-block-view.md) | `unlimitade-storage/src/app/favorites/page.tsx`, `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented |
| FR-14 | The user searches files by name, with type and date filters. | `README.md` | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/search/route.ts`, `unlimitade-storage/src/app/search/page.tsx` | None (no automated test) | Implemented |
| FR-15 | The user tags files. | `README.md` (data model) | [§5](../architecture/05-building-block-view.md) | `unlimitade-storage/src/app/api/files/[fileId]/route.ts`, `unlimitade-storage/prisma/schema.prisma` | None (no automated test) | Partial (API and schema only, no screen uses tags, see R15) |
| FR-16 | The user switches between light and dark themes. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md) | `unlimitade-storage/src/components/layout/theme-toggle.tsx` | None (no automated test) | Implemented |
| FR-17 | Breadcrumbs show the path of the current folder. | `README.md` | [§5](../architecture/05-building-block-view.md) | `unlimitade-storage/src/components/layout/breadcrumbs.tsx`, `unlimitade-storage/src/app/drive/[folderId]/page.tsx` | None (no automated test) | Partial (path list is never filled, see R5) |
| FR-18 | The Drive view lists the files and folders in the current folder. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0006](../adr/0006-swr-and-zustand-client-state.md) | `unlimitade-storage/src/app/drive/page.tsx`, `unlimitade-storage/src/app/drive/[folderId]/page.tsx`, `unlimitade-storage/src/hooks/use-files.ts` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Telegram login data is checked with HMAC-SHA256 and must be at most one day old. | `README.md` (Security) | [§8](../architecture/08-crosscutting-concepts.md), [QS-02](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/lib/auth/validate.ts` | None (no automated test) | Implemented |
| NFR-02 | The session cookie is encrypted, HTTP only, SameSite Lax, valid for 30 days, and secure in production. | `README.md` (Security) | [§8](../architecture/08-crosscutting-concepts.md), [QS-03](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/lib/auth/session.ts` | None (no automated test) | Partial (falls back to a default secret when `SESSION_SECRET` is unset, see R1) |
| NFR-03 | Every file and folder query is limited to the signed-in user. | `README.md` (Security) | [§8](../architecture/08-crosscutting-concepts.md), [QS-01](../architecture/10-quality-requirements.md) | `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/app/api/files/[fileId]/route.ts`, `unlimitade-storage/src/app/api/folders/[folderId]/route.ts`, `unlimitade-storage/src/app/api/search/route.ts` | None (no automated test) | Partial (folder IDs in updates are not checked for ownership, see R4) |
| NFR-04 | Uploads are limited to 30 per user per minute (inferred from code). | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [QS-06](../architecture/10-quality-requirements.md) | `unlimitade-storage/src/lib/rate-limit.ts`, `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented (counter is per process, see R9) |
| NFR-05 | File names and MIME types are cleaned before they are stored (inferred from code). | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `unlimitade-storage/src/app/api/files/route.ts` | None (no automated test) | Implemented |
| NFR-06 | The dev login route is not available outside development. | `README.md` (User Manual, Login) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-telegram-login-and-iron-session.md) | `unlimitade-storage/src/app/api/auth/dev/route.ts`, `unlimitade-storage/src/components/auth/dev-login.tsx` | None (no automated test) | Implemented |
| NFR-07 | Secrets come from environment variables. Real env files are git-ignored. | `README.md` (Getting Started) | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `unlimitade-storage/.env.example`, `unlimitade-storage/.gitignore`, `unlimitade-storage/src/lib/telegram/bot.ts` | None (no automated test) | Implemented |
| NFR-08 | The app can run on Vercel or a Node host, with a hosted database before production. | `README.md` (Deployment, Production Checklist) | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-sqlite-prisma-libsql-metadata.md) | `unlimitade-storage/package.json`, `unlimitade-storage/src/lib/db.ts` | None (no automated test) | Partial (database path is fixed to a local file, see R2) |
| NFR-09 | Changes are checked by automated tests before release. | Inferred from code | [§10](../architecture/10-quality-requirements.md), [QS-09](../architecture/10-quality-requirements.md) | `unlimitade-storage/package.json` (lint script only) | None (no automated test) | Not implemented (see R7) |
| NFR-10 | The layout works on desktop and mobile browsers. | `README.md` (Technical Features, Responsive UI) | [§5](../architecture/05-building-block-view.md) | `unlimitade-storage/src/app/globals.css`, `unlimitade-storage/src/components/layout/sidebar.tsx` | None (no automated test) | Unverified (needs a browser check) |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 18 |
| Non-functional requirements (NFR) | 10 |
| Total requirements | 28 |
| Requirements with automated tests | 0 of 28 (0 FR, 0 NFR) |
| Implemented | 17 (12 FR, 5 NFR) |
| Partial | 9 (6 FR, 3 NFR) |
| Not implemented | 1 (NFR-09) |
| Unverified | 1 (NFR-10) |

## Gaps

### Requirements without automated tests

All 28 requirements have no automated test. The repository has no test files and no test script (see [risk R7](../architecture/11-risks-and-technical-debt.md)).

### Partial or missing requirements

- FR-04, FR-09, NFR-03: ownership is not checked for folder IDs in updates (R4).
- FR-08: downloads above the documented 20 MB Bot API limit may fail (R3).
- FR-12: photo dates are never saved (R6).
- FR-15: tags have no screen (R15).
- FR-17: breadcrumbs stay empty (R5).
- NFR-02: default session secret (R1).
- NFR-08: fixed local database path (R2).
- NFR-09: no automated tests or CI (R7).

### Documented features missing from the code

These come from the README roadmap and comparison table. They are not requirements in this matrix:

- File sharing with links (README says "Not yet").
- Bulk file operations: select, delete, move.
- Drag and drop to move files between folders.
- Storage analytics dashboard.
- Mobile-optimised PWA.
- Multi-user support with access controls (PLAN.md also lists it).
- File versioning.
- Trash or recycle bin.
- File chunking for files over 2 GB (PLAN.md Phase 2 and Strategy 2 are not built).
