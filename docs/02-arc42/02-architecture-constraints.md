# 2. Architecture constraints

This section lists the constraints that limit the design. Each one comes from a manifest, a config file, the code or the README.

## Technical constraints

| Constraint | Background / evidence | Effect |
|------------|-----------------------|--------|
| Next.js 16.2.1 with the App Router, React 19.2.4, TypeScript 5. | `unlimitade-storage/package.json`. The App Router layout is in `unlimitade-storage/src/app/`. | Route handlers and pages follow the App Router conventions. |
| Next.js has breaking changes compared with older releases. | `unlimitade-storage/AGENTS.md` | Read the Next.js docs that ship with the installed version before writing framework code. See [ADR-0002](../04-adr/0002-nextjs-app-router-monolith.md). |
| Upload path split at 50 MB. Files up to 50 MB use the Telegram Bot API. Larger files use MTProto. | `unlimitade-storage/src/lib/telegram/upload.ts` (`FIFTY_MB`). | Larger files need the MTProto client, which needs an API ID, API hash and session string (`TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, `TELEGRAM_SESSION`). See [ADR-0007](../04-adr/0007-split-upload-path-at-50-mb.md). |
| Download uses the Bot API `getFile` call for all files. The code comment says that call supports files up to 20 MB. | `unlimitade-storage/src/lib/telegram/download.ts` (doc comment). | Downloads of larger files may fail. See [R3](11-risks-and-technical-debt.md). |
| Maximum upload size is 2 GB. | `unlimitade-storage/src/app/api/files/route.ts` (`MAX_FILE_SIZE`). | Larger uploads get HTTP 413. |
| The Telegram Login Widget loads a script from `telegram.org` for a bot username. | `unlimitade-storage/src/components/auth/telegram-login.tsx`, `README.md` (Getting Started). | Local development uses the dev login, or a public domain, because the widget needs a real domain (README). |
| Metadata is a SQLite file, accessed through Prisma and the LibSQL adapter. | `unlimitade-storage/prisma/schema.prisma` (`provider = "sqlite"`), `unlimitade-storage/src/lib/db.ts` (`file:dev.db`). | A single-file database. Not suited to several server instances (inferred from SQLite design). |
| The Prisma client is generated into `unlimitade-storage/src/generated/prisma`, which is git-ignored. | `unlimitade-storage/prisma/schema.prisma` (`output`), `unlimitade-storage/.gitignore`. | The client must be generated after install and before the app runs. Run `npx prisma generate` again after a schema change. |
| Prisma 7 with a LibSQL adapter (`@prisma/adapter-libsql`). | `unlimitade-storage/package.json`. | Connection settings live in code, not in the environment (see [R2](11-risks-and-technical-debt.md)). |
| Node.js 18 or later. | `README.md` (Prerequisites). | The runtime minimum stated in the README. |

## Organisational constraints

- No CI workflow files exist in the repository. The `.github/workflows/` folder is absent. Checks run by hand.
- No automated tests exist. `unlimitade-storage/package.json` has no test script and the repository has no test files.
- The README states the project is MIT licensed, but no `LICENSE` file is in the repository. See [R12](11-risks-and-technical-debt.md).
- The repository is a single-developer project. The README gives no team, course or deadline context.

## Conventions

These are observed in the code.

- Import alias `@/` points to `unlimitade-storage/src`, for example `unlimitade-storage/src/lib/db.ts` is imported as `@/lib/db`.
- App Router file names: `page.tsx`, `layout.tsx`, `route.ts`.
- Dynamic route folders use brackets, for example `unlimitade-storage/src/app/api/files/[fileId]/route.ts`.
- Hooks, library and store file names use kebab-case, as `ARCHITECTURE.md` states.
- API errors return JSON with an `error` field and an HTTP status code.
- Route handlers read `params` as a promise, as the App Router signature requires.
- Globals for the Prisma client and Telegram bot are kept on `globalThis` outside production, to survive hot reloads (`unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/src/lib/telegram/bot.ts`).

**Evidence:** `unlimitade-storage/package.json`, `unlimitade-storage/prisma/schema.prisma`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/telegram/download.ts`, `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/AGENTS.md`, `unlimitade-storage/.gitignore`, `README.md`.

## Related

- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Deployment view](07-deployment-view.md)
- [C4 Level 2: Container](../03-c4-model/02-container.md)
