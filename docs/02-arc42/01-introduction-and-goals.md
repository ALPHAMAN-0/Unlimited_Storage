# 1. Introduction and goals

Unlimitade Storage gives a user a Google Drive-like web interface for files. The file bytes are stored in a private Telegram channel. A local database keeps file names, folders, sizes, thumbnails and Telegram IDs.

## Requirements overview

The system lets a signed-in user upload, organise, preview, search and download files. The full list, with status and code paths, is in the [traceability matrix](../05-rtm/README.md). The key features are:

- Sign in with the Telegram Login Widget. A dev login exists for local development only ([FR-01](../05-rtm/README.md#functional-requirements), [FR-02](../05-rtm/README.md#functional-requirements)).
- Upload files by drag and drop or the file picker, with per-file progress ([FR-05](../05-rtm/README.md#functional-requirements)).
- Create, rename, move and delete folders. Folders nest ([FR-03](../05-rtm/README.md#functional-requirements), [FR-04](../05-rtm/README.md#functional-requirements)).
- Rename, move, favourite and delete files ([FR-09](../05-rtm/README.md#functional-requirements), [FR-10](../05-rtm/README.md#functional-requirements)). Tags have an API but no user interface ([FR-15](../05-rtm/README.md#functional-requirements)).
- Preview images and videos full screen, with arrow-key navigation ([FR-11](../05-rtm/README.md#functional-requirements)).
- Thumbnails for images, at most 400 by 400 pixels, WebP ([FR-07](../05-rtm/README.md#functional-requirements)).
- Views for Drive, Photos, Favorites and Search ([FR-12](../05-rtm/README.md#functional-requirements), [FR-13](../05-rtm/README.md#functional-requirements), [FR-14](../05-rtm/README.md#functional-requirements), [FR-18](../05-rtm/README.md#functional-requirements)).
- Search by file name, with type and date filters ([FR-14](../05-rtm/README.md#functional-requirements)).
- Light and dark theme ([FR-16](../05-rtm/README.md#functional-requirements)).

## Quality goals

| Priority | Goal | Motivation | Requirement | Evidence in code |
|----------|------|------------|-------------|------------------|
| 1 | Security: data isolation | A user must not read or change another user's files. | [NFR-03](../05-rtm/README.md#non-functional-requirements) | Every file and folder query filters by `userId`, for example `unlimitade-storage/src/app/api/files/[fileId]/route.ts`. |
| 2 | Security: verified sign-in | Login uses Telegram-signed data, not passwords. | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-02](../05-rtm/README.md#non-functional-requirements) | HMAC check in `unlimitade-storage/src/lib/auth/validate.ts`. Encrypted cookie in `unlimitade-storage/src/lib/auth/session.ts`. |
| 3 | Low running cost | The product promise is free storage (inferred from the README and `unlimitade-storage/PLAN.md`). | [NFR-08](../05-rtm/README.md#non-functional-requirements) | SQLite file and Telegram storage, no paid storage service (`unlimitade-storage/PLAN.md`, "Why Approach 1"). |
| 4 | Large file support | Files up to 2 GB are accepted, with MTProto for files over 50 MB. | [FR-06](../05-rtm/README.md#functional-requirements) | `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`. |
| 5 | Simple deployment | One app, one deploy target. | [NFR-08](../05-rtm/README.md#non-functional-requirements) | Single package manifest in `unlimitade-storage/package.json`. |

The priority order is the one the code suggests (inferred). The README does not rank the goals.

## Stakeholders

| Role | Interest |
|------|----------|
| End user (individuals, students, developers, as the README describes) | Store and find files for free, with a familiar interface. |
| Operator (the person who runs the app) | Creates the Telegram bot and channel, sets the environment variables and keeps the app running. |
| Maintainer | Keeps the code changeable and the docs in step with it. |
| Telegram (external platform) | Provides the Bot API, MTProto and the Login Widget. The app depends on its rules and limits. |

**Evidence:** `README.md` (sections "The Idea" and "Features"), `unlimitade-storage/package.json`, `unlimitade-storage/src/app/api/files/route.ts`.
