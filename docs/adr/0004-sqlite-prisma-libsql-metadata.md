# ADR-0004: Keep metadata in SQLite through Prisma and LibSQL

**Date**: 2026-03-25
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is from the name of the initial migration folder, `20260325133946_init`, which is the earliest dated evidence in the repo.

## Context
The app stores users, folders, file metadata, tags and favourites. File bytes are not stored here (see [ADR-0003](0003-store-file-bytes-in-telegram-channel.md)). The project is a single-developer app that should run with no database server. The schema is in `unlimitade-storage/prisma/schema.prisma`, and the first migration is in `unlimitade-storage/prisma/migrations`. `unlimitade-storage/PLAN.md` lists SQLite for development and a hosted database for production.

## Decision
We use SQLite as the database. Prisma defines the schema and generates the client. The runtime client uses the Prisma libsql adapter with the libsql client package.

## Alternatives Considered
### Alternative 1: PostgreSQL
- **Pros**: Full SQL, suited to several users and servers. (PLAN.md)
- **Cons**: A server to run and pay for.
- **Why not**: PLAN.md lists it as a production option for later (Phase 2).

### Alternative 2: Turso (hosted LibSQL)
- **Pros**: The same SQLite protocol, hosted, suits serverless hosting. (PLAN.md)
- **Cons**: Hosted account and configuration.
- **Why not**: Not chosen yet. The README suggests it as the production database path. The runtime code already uses LibSQL, so a move is mainly a configuration change (inferred).

### Alternative 3: MongoDB or Redis
- **Pros**: Flexible schema, or fast cache (PLAN.md).
- **Cons**: Another service. Relational data fits SQLite well (inferred).
- **Why not**: PLAN.md lists both as options without choosing them.

### Alternative 4: Store metadata in Telegram captions
- **Pros**: No database at all. (PLAN.md)
- **Cons**: Hard to query, search and sort.
- **Why not**: The search and folder features need queries (inferred).

## Consequences
### Positive
- No database server to run for development.
- Prisma types flow from the schema to the API handlers.
- Migrations are kept in the repo.

### Negative
- A single SQLite file. Not suited to several server instances.
- The runtime client has the file path `file:dev.db` written in code. `DATABASE_URL` is not read at runtime (see [risk R2](../architecture/11-risks-and-technical-debt.md)).
- The Prisma client must be generated after install. It is not committed.

### Risks
- Serverless hosts may not allow writes to a local file (inferred). The README asks for a hosted database before production.
