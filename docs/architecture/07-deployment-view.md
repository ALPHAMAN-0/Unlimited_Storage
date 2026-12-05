# 7. Deployment view

## Build and run

All commands run from `unlimitade-storage/`, which is the only package in the repository.

| Step | Command | Notes | Source |
|------|---------|-------|--------|
| Install | `npm install` | Installs the dependencies in `package.json`. | `unlimitade-storage/package.json` |
| Create the env file | Copy the example env file to a local env file | Fill in real values. The local env file is git-ignored. | `unlimitade-storage/.env.example`, `unlimitade-storage/.gitignore` |
| Generate the Prisma client | `npx prisma generate` | Writes the client into the git-ignored generated folder. Run again after schema changes. | `unlimitade-storage/prisma/schema.prisma` |
| Create or update tables | `npx prisma db push` | Applies the schema to the SQLite file. | `unlimitade-storage/prisma.config.ts` |
| Development server | `npm run dev` | Runs `next dev`. | `unlimitade-storage/package.json` |
| Production build | `npm run build` | Runs `next build`. | `unlimitade-storage/package.json` |
| Production server | `npm run start` | Runs `next start`. | `unlimitade-storage/package.json` |
| Lint | `npm run lint` | Runs ESLint. | `unlimitade-storage/eslint.config.mjs` |

There is no test script.

The README also lists a migration folder, `unlimitade-storage/prisma/migrations`, which holds one initial migration.

## Hosting

- The README recommends Vercel. It asks for the environment variables to be set in the Vercel dashboard and for a hosted database to replace SQLite (README, Deployment section).
- The repository has no `Dockerfile`, no `vercel.json` and no CI workflow file. Hosting setup is not in the repo.
- The database URL in `unlimitade-storage/src/lib/db.ts` is fixed to a local file. See [risk R2](11-risks-and-technical-debt.md).

```mermaid
flowchart TD
    Dev["Developer machine"]
    Build["npm run build"]
    Start["npm run start"]
    Host["Node host or Vercel (inferred from README)"]
    DBFile["Local SQLite file"]
    Tg["Telegram Bot API and channel"]

    Dev --> Build
    Build --> Start
    Start --> Host
    Host --> DBFile
    Host --> Tg
```

## Environment variables

Only names are listed here. Values are secret or deployment-specific.

| Name | Used by | Purpose |
|------|---------|---------|
| `DATABASE_URL` | `unlimitade-storage/prisma.config.ts` | Read by Prisma CLI. The runtime client does not read it (see R2). |
| `BOT_TOKEN` | Telegram bot, upload, download, thumbnails, login check, MTProto auth | Bot token from BotFather. |
| `BOT_USERNAME` | Listed in `unlimitade-storage/.env.example` only | Not read by the source code. |
| `NEXT_PUBLIC_BOT_USERNAME` | `unlimitade-storage/src/components/auth/telegram-login.tsx` | Bot username for the login widget. Exposed to the browser. |
| `CHANNEL_ID` | `unlimitade-storage/src/lib/telegram/bot.ts` | Private channel ID. Defaults to an empty string. |
| `TELEGRAM_API_ID` | `unlimitade-storage/src/lib/telegram/mtproto.ts` | API ID for files over 50 MB. |
| `TELEGRAM_API_HASH` | `unlimitade-storage/src/lib/telegram/mtproto.ts` | API hash for files over 50 MB. |
| `TELEGRAM_SESSION` | `unlimitade-storage/src/lib/telegram/mtproto.ts` | MTProto session string, made by `unlimitade-storage/scripts/generate-session.mjs`. |
| `SESSION_SECRET` | `unlimitade-storage/src/lib/auth/session.ts` | Password for the encrypted session cookie. |
| `NODE_ENV` | Several files | Enables dev login only in development, sets secure cookies in production, and keeps the Bot and Prisma clients on the global object outside production. |

## Related

- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Risks and technical debt](11-risks-and-technical-debt.md)
