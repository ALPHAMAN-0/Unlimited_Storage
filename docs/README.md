# Unlimitade Storage: documentation

Unlimitade Storage is a web file manager. It keeps the file bytes as messages in a private Telegram channel and keeps names, folders and IDs in a local SQLite database. The app is a single Next.js (App Router, TypeScript) project in `unlimitade-storage/`.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files were already in the repository. This docs set links to them and does not copy them.

- [components/](components/): the project's own component notes (API routes, auth, components, database, hooks and state, middleware, pages, Telegram, thumbnails). Not changed by this docs set.
- [../README.md](../README.md): project overview, setup steps, user manual, deployment, roadmap and security notes.
- [../ARCHITECTURE.md](../ARCHITECTURE.md): short architecture map with a directory table and entry points.
- [../CLAUDE.md](../CLAUDE.md): command and convention notes for tools.
- [../unlimitade-storage/PLAN.md](../unlimitade-storage/PLAN.md): the original build plan, with the eight approaches and storage strategies that were compared. The ADRs cite it.
- [../unlimitade-storage/AGENTS.md](../unlimitade-storage/AGENTS.md): warning that this Next.js version has breaking changes compared with older releases.
- [../Obsidian Vault/](../Obsidian%20Vault/Home.md): a set of Obsidian notes that describe the same code. Out of scope for these docs.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `2248334` | Migrated to the five-pillar layout. Every fact re-checked against the code at this commit. |
| 2026-12-05 | `2248334` | First backfill, in the older layout (arc42 in `architecture/`, Nygard-style ADRs in `adr/`, RTM in `requirements/`). |
