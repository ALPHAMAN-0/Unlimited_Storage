---
status: accepted
date: 2026-03-26
decision-makers: project maintainers
---

# Keep metadata in SQLite through Prisma and LibSQL

## Context and Problem Statement

The app stores users, folders, file metadata, tags and favourites. The file bytes are not stored here (see [ADR-0003](0003-store-file-bytes-in-telegram-channel.md)). The project is a single-developer app that should run with no database server to install. Which database and access layer should it use?

## Decision Drivers

* No database server to run for development.
* Relational data with foreign keys (folders, files, tags).
* Typed queries and migrations kept in the repository.

## Considered Options

* SQLite through Prisma, with the LibSQL adapter
* PostgreSQL
* Turso (hosted LibSQL)
* MongoDB or Redis
* Store metadata in Telegram captions

## Decision Outcome

Chosen option: "SQLite through Prisma, with the LibSQL adapter", because it needs no server to run, the data is relational, and Prisma gives typed queries and migrations. Prisma defines the schema (`unlimitade-storage/prisma/schema.prisma`) and generates the client. The runtime client uses the Prisma LibSQL adapter with `@libsql/client`.

### Consequences

* Good, because there is no database server to run for development.
* Good, because Prisma types flow from the schema to the API handlers.
* Good, because migrations are kept in the repository (`unlimitade-storage/prisma/migrations`).
* Bad, because a single SQLite file is not suited to several server instances.
* Bad, because the runtime client has the path `file:dev.db` written in code. `DATABASE_URL` is not read at runtime (see [R2](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because the Prisma client must be generated after install. It is not committed.

### Confirmation

`unlimitade-storage/package.json` lists `@prisma/client`, `@prisma/adapter-libsql` and `@libsql/client`. All database access goes through `unlimitade-storage/src/lib/db.ts`. A second database client in the code would contradict this decision.

## Pros and Cons of the Options

### PostgreSQL

* Good, because it is full SQL and suited to several users and servers (`PLAN.md`).
* Bad, because a server must be run and paid for.
* Neutral, because `PLAN.md` lists it as a production option for a later phase.

### Turso (hosted LibSQL)

* Good, because it uses the same SQLite protocol, is hosted and suits serverless hosting (`PLAN.md`).
* Bad, because it needs a hosted account and configuration.
* Neutral, because it is not chosen yet. The runtime code already uses LibSQL, so a move is mainly a configuration change (inferred).

### MongoDB or Redis

* Good, because the schema is flexible, or the cache is fast (`PLAN.md`).
* Bad, because it is another service, and relational data fits SQLite well (inferred).
* Neutral, because `PLAN.md` lists both without choosing one.

### Store metadata in Telegram captions

* Good, because there is no database at all (`PLAN.md`).
* Bad, because search, sorting and folder queries are hard (inferred).

## More Information

Backfilled on 2026-03-26 from the code and converted to MADR on 2026-12-06. The date is the first commit that adds the initial migration folder `unlimitade-storage/prisma/migrations/20260325133946_init` (git first records it on 2026-03-26; the folder name carries 2026-03-25). Other evidence: `unlimitade-storage/src/lib/db.ts`, `unlimitade-storage/PLAN.md` (Database Options). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Serverless hosts may not allow writes to a local file (inferred). The README asks for a hosted database before production.
