# 1. Introduction and goals

## Purpose

Unlimitade Storage gives a user a Google Drive-like web interface for files. The file bytes are stored in a private Telegram channel. A local database keeps the file names, folders, sizes, thumbnails and Telegram IDs. The app is for individuals who want to store many files without a storage subscription. The README describes the target users as individuals, students and developers.

Source: `README.md` (section "The Idea"), `unlimitade-storage/package.json`.

## Key features

These features are present in the code. See the [traceability matrix](../requirements/traceability-matrix.md) for the status of each one.

- Sign in with the Telegram Login Widget. A dev login exists for local development only.
- Upload files by drag and drop or the file picker, with per-file progress.
- Create, rename, move and delete folders. Folders nest.
- Rename, move, favourite and delete files. Tags have an API but no user interface yet.
- Preview images and videos in a full-screen view with arrow-key navigation.
- Thumbnails for images (400 by 400 pixels, WebP).
- Views for Drive, Photos (images and videos), Favorites and Search.
- Search by file name, with type and date filters.
- Light and dark theme.

## Quality goals

| Priority | Goal | Why it matters | Evidence in code |
|----------|------|----------------|------------------|
| 1 | Data isolation | A user must not read or change another user's files. | Every file and folder query filters by `userId`, for example `unlimitade-storage/src/app/api/files/[fileId]/route.ts`. |
| 2 | Secure sign-in | Login uses Telegram data, not passwords. | HMAC check in `unlimitade-storage/src/lib/auth/validate.ts`. Encrypted cookie in `unlimitade-storage/src/lib/auth/session.ts`. |
| 3 | Low running cost | The product promise is free storage. | SQLite file and Telegram storage, no paid storage service (`unlimitade-storage/PLAN.md`, "Why Approach 1"). |
| 4 | Large file support | Files up to 2 GB are accepted, with MTProto for files over 50 MB. | `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`. |
| 5 | Simple deployment | One app, one deploy target. | Single manifest in `unlimitade-storage/package.json`. |

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| End users (individuals, students, developers) | Store and find files for free, with a familiar interface. |
| Repository maintainers | Keep the app running and the code changeable. |
| Telegram (external platform) | Provides the Bot API, MTProto and the Login Widget. The app depends on its rules and limits. |
