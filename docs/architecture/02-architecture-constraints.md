# 2. Architecture constraints

## Technical constraints

| Constraint | Source | Effect |
|------------|--------|--------|
| Telegram Bot API upload path is used for files up to 50 MB. | `unlimitade-storage/src/lib/telegram/upload.ts` (`FIFTY_MB`) | Larger files need the MTProto client, which needs an API ID, API hash and session string. |
| Bot API download path is documented in code for files up to 20 MB. | `unlimitade-storage/src/lib/telegram/download.ts` (doc comment) | Downloads of larger files may fail. See [risk R3](11-risks-and-technical-debt.md). |
| Maximum file size is 2 GB. | `unlimitade-storage/src/app/api/files/route.ts` (`MAX_FILE_SIZE`) | Larger uploads get HTTP 413. |
| Telegram Login Widget needs a real domain. | `README.md` (Getting Started note) | Local development uses the dev login or a tunnel. |
| Database is a SQLite file, with the LibSQL adapter. | `unlimitade-storage/prisma/schema.prisma`, `unlimitade-storage/src/lib/db.ts` | Single-file database. Not suited to several server instances (inferred from SQLite design). |
| The Prisma client is generated into a git-ignored folder under the app's source tree (`unlimitade-storage/src`). | `unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/.gitignore` | The client must be generated after install and before the app runs. |
| Node.js 18 or later. | `README.md` (Prerequisites) | Runtime minimum stated in the README. |
| The Next.js version has breaking changes compared with older releases. | `unlimitade-storage/AGENTS.md` | Developers should read the Next.js docs that ship with the installed version. |

## Organisational constraints

- No CI workflow files exist in the repository (no GitHub Actions workflow folder). Checks run by hand.
- No automated tests exist. `unlimitade-storage/package.json` has no test script.
- The README states the project is MIT licensed, but no `LICENSE` file is in the repository. See [risk R12](11-risks-and-technical-debt.md).

## Conventions

These are observed in the code.

- The import alias with an at-sign prefix points to `unlimitade-storage/src`, for example the session module under the lib auth folder (`unlimitade-storage/src/app/api/files/route.ts`).
- App Router file names: `page.tsx`, `layout.tsx`, `route.ts`.
- Dynamic route folders use brackets, for example `unlimitade-storage/src/app/api/files/[fileId]/route.ts`.
- Hooks, library and store file names use kebab-case, as stated in `ARCHITECTURE.md`.
- API errors return JSON with an `error` field and an HTTP status code.
- Route handlers read `params` as a promise, as the App Router signature requires.

## Related

- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Deployment view](07-deployment-view.md)
