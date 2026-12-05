# C4 Deployment: how the app runs

This supplementary diagram shows where the parts run. The repository has no Dockerfile, no `vercel.json` and no CI deploy job. The README recommends Vercel, and its Production Checklist asks for a hosted database. Only the local run and the README's suggestion are shown.

```mermaid
flowchart TB
    subgraph devbox ["Developer or operator machine [Deployment node]"]
        build["<b>Build and run</b><br/>[Deployment node: npm run build, npm run start]"]
    end
    subgraph host ["Node host or Vercel [Deployment node: inferred from README]"]
        appI["<b>Next.js App</b><br/>[Container: Next.js 16, Node.js]"]
    end
    subgraph fs ["Server file system [Deployment node: local disk]"]
        dbI[("<b>Metadata Database</b><br/>[Container: SQLite file dev.db]")]
    end
    tg["<b>Telegram Bot API and channel</b><br/>[External System]"]

    build -->|"Starts the app on<br/>[Node.js]"| appI
    appI -->|"Reads and writes<br/>[file path in code]"| dbI
    appI -->|"Calls the Bot API and MTProto<br/>[HTTPS, MTProto]"| tg

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class appI,dbI c4container
    class tg c4external
    style devbox fill:none,stroke:#444444
    style host fill:none,stroke:#444444
    style fs fill:none,stroke:#444444
```

## Elements

| Element | Type | Where it runs | Notes |
|---------|------|---------------|-------|
| Build and run | Deployment node | The developer's or operator's machine | `npm install`, `npx prisma generate`, `npx prisma db push`, `npm run build`, `npm run start`. |
| Node host or Vercel | Deployment node | Inferred from the README | The README recommends Vercel. The repository has no hosting configuration. |
| Next.js App | Container instance | The host above | One process for the pages and the API. |
| Metadata Database | Container instance | The server's disk | The SQLite file `file:dev.db`, relative to the working directory. A serverless host may not allow writes to it (inferred). |
| Telegram Bot API and channel | External system | Telegram | Holds the file bytes. |

## Notes

- The database file path is fixed in code, so the database cannot be moved by changing `DATABASE_URL` (see [R2](../02-arc42/11-risks-and-technical-debt.md)).
- The production checklist in the README asks for a hosted database and for backups of the database. The Telegram channel is the only copy of the file bytes (see [R10](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `unlimitade-storage/package.json`, `unlimitade-storage/prisma.config.ts`, `unlimitade-storage/src/lib/db.ts`, `README.md` (Deployment and Production Checklist).
