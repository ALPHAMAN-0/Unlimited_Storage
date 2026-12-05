# ADR-0002: Use one Next.js App Router app for UI and API

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the plan file, which has no date.

## Context
The app needs a browser interface, a JSON API, file uploads and downloads, and server-side code that calls the Telegram APIs. The project is a single developer's app with a free-hosting goal. `unlimitade-storage/PLAN.md` compares eight approaches and marks the Next.js monolith as "Current". It lists a split frontend and API as a later phase. Everything lives in one package, `unlimitade-storage/package.json`.

## Decision
We use one Next.js 16 app with the App Router. Pages, layouts and API route handlers live in `unlimitade-storage/src/app`. Server helpers live in `unlimitade-storage/src/lib`.

## Alternatives Considered
### Alternative 1: Separate frontend and backend API
- **Pros**: Each part scales and deploys on its own. Supports other clients later.
- **Cons**: Two projects to build and host. Extra hosting cost (PLAN.md estimates about $5 a month).
- **Why not**: PLAN.md lists it as Phase 2, after the MVP. The repo does not say more (inferred).

### Alternative 2: Desktop app (Electron) or mobile app (React Native)
- **Pros**: Offline use and native features.
- **Cons**: Packaging, app store review, extra stack.
- **Why not**: PLAN.md marks them as later options (Phase 3).

## Consequences
### Positive
- One codebase and one deploy target.
- Types are shared between the API handlers and the pages.
- Hosting on Vercel is possible at no cost, as the README and PLAN.md describe.

### Negative
- API routes share a process with the UI. Heavy uploads and downloads can affect page rendering on a small host.
- Moving to a separate API later needs a re-plan of the routes.

### Risks
- The Next.js major version has breaking changes compared with older releases. `unlimitade-storage/AGENTS.md` warns about this, so upgrades need care.
