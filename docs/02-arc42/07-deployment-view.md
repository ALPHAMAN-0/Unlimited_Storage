# 7. Deployment view

This section describes how the app is built, run and configured. The diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build and run

All commands run from `unlimitade-storage/`, which is the only package in the repository. The repository root has no manifest.

| Step | Command | Notes | Source |
|------|---------|-------|--------|
| Install | `npm install` | Installs the dependencies in `package.json`. | `unlimitade-storage/package.json` |
| Create the env file | Copy `.env.example` to `.env` | Fill in real values. Env files are git-ignored (only the example is committed). | `unlimitade-storage/.env.example`, `unlimitade-storage/.gitignore` |
| Generate the Prisma client | `npx prisma generate` | Writes the client into `src/generated/prisma`. Run again after schema changes. | `unlimitade-storage/prisma/schema.prisma` |
| Create or update tables | `npx prisma db push` | Applies the schema to the SQLite file. | `README.md` (Getting Started), `unlimitade-storage/prisma.config.ts` |
| Development server | `npm run dev` | Runs `next dev`. | `unlimitade-storage/package.json` |
| Production build | `npm run build` | Runs `next build`. | `unlimitade-storage/package.json` |
| Production server | `npm run start` | Runs `next start`. | `unlimitade-storage/package.json` |
| Lint | `npm run lint` | Runs ESLint. | `unlimitade-storage/eslint.config.mjs` |

There is no test script. The migration folder `unlimitade-storage/prisma/migrations/` holds one initial migration, `20260325133946_init`.

## Hosting

- The README recommends Vercel. It asks for the environment variables to be set in the Vercel dashboard, and for a hosted database to replace SQLite before production (`README.md`, Deployment section).
- The repository has no `Dockerfile`, no `vercel.json`, no `netlify.toml` and no CI workflow file. Hosting setup is not in the repository.
- The database file is fixed in code to `file:dev.db`, relative to the server's working directory. See [R2](11-risks-and-technical-debt.md).

## Environment variables

Only names are listed here. Values are secret or deployment-specific and are never written in the docs.

| Name | Used by | Purpose | Required |
|------|---------|---------|----------|
| `DATABASE_URL` | `unlimitade-storage/prisma.config.ts` | Read by the Prisma CLI only. The runtime client does not read it (see [R2](11-risks-and-technical-debt.md)). | For Prisma CLI commands |
| `BOT_TOKEN` | Bot client, upload, download, thumbnails, login check, MTProto session check | Bot token from BotFather. | Yes |
| `NEXT_PUBLIC_BOT_USERNAME` | `unlimitade-storage/src/components/auth/telegram-login.tsx` | Bot username for the Login Widget. Exposed to the browser. | Yes, for Telegram sign-in |
| `CHANNEL_ID` | `unlimitade-storage/src/lib/telegram/bot.ts` | ID of the private channel. Defaults to an empty string. | Yes |
| `TELEGRAM_API_ID` | `unlimitade-storage/src/lib/telegram/mtproto.ts` | API ID for files over 50 MB. | Only for large files |
| `TELEGRAM_API_HASH` | `unlimitade-storage/src/lib/telegram/mtproto.ts` | API hash for files over 50 MB. | Only for large files |
| `TELEGRAM_SESSION` | `unlimitade-storage/src/lib/telegram/mtproto.ts` | MTProto session string, made by `unlimitade-storage/scripts/generate-session.mjs`. | Only for large files |
| `SESSION_SECRET` | `unlimitade-storage/src/lib/auth/session.ts` | Password for the encrypted session cookie. Falls back to a built-in default when unset (see [R1](11-risks-and-technical-debt.md)). | Yes, in production |
| `BOT_USERNAME` | Listed in `unlimitade-storage/.env.example` only | Not read by the source code (see [R18](11-risks-and-technical-debt.md)). | No |
| `NODE_ENV` | Several files | Enables the dev login only in development, sets secure cookies in production, and keeps the Bot and Prisma clients on the global object outside production. | Set by the runtime |

**Evidence:** `unlimitade-storage/package.json`, `unlimitade-storage/prisma.config.ts`, `unlimitade-storage/.env.example` (names only), `unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/src/lib/telegram/bot.ts`, `unlimitade-storage/src/lib/telegram/mtproto.ts`, `unlimitade-storage/src/lib/auth/session.ts`, `README.md`.

## Related

- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Risks and technical debt](11-risks-and-technical-debt.md)
- [C4 Deployment](../03-c4-model/05-deployment.md)
