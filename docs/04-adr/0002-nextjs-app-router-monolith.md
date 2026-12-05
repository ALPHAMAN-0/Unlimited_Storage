---
status: accepted
date: 2026-03-26
decision-makers: project maintainers
---

# Use one Next.js App Router app for UI and API

## Context and Problem Statement

The app needs a browser interface, a JSON API, file uploads and downloads, and server-side code that calls the Telegram APIs. It is a single developer's app with a free-hosting goal. Which application structure should it use?

## Decision Drivers

* One codebase and one deploy target.
* Types shared between API handlers and pages.
* Hosting that costs nothing to start.

## Considered Options

* One Next.js App Router app for pages, layouts and API route handlers
* Separate frontend and backend API
* Desktop app (Electron) or mobile app (React Native)

## Decision Outcome

Chosen option: "One Next.js App Router app for pages, layouts and API route handlers", because the project is a single app with one deploy target, and `unlimitade-storage/PLAN.md` marks this approach as the current one. Pages and layouts live in `unlimitade-storage/src/app`. Server helpers live in `unlimitade-storage/src/lib`. The app uses Next.js 16.2.1 (`unlimitade-storage/package.json`).

### Consequences

* Good, because one codebase and one deploy target.
* Good, because types are shared between the API handlers and the pages.
* Good, because hosting on Vercel is possible at no cost, as the README and `PLAN.md` describe.
* Bad, because API routes share a process with the UI. Heavy uploads and downloads can affect page rendering on a small host.
* Bad, because moving to a separate API later needs a re-plan of the routes.

### Confirmation

`unlimitade-storage/package.json` lists `next` as the framework and has one `dev`, `build` and `start` script set. Route handlers are under `unlimitade-storage/src/app/api`. A second package that serves the API would contradict this decision.

## Pros and Cons of the Options

### Separate frontend and backend API

* Good, because each part scales and deploys on its own.
* Good, because other clients can use the API later.
* Bad, because there are two projects to build and host. `PLAN.md` estimates about $5 a month of hosting (inferred from the plan).

### Desktop app (Electron) or mobile app (React Native)

* Good, because they work offline and can use native features.
* Bad, because of packaging, app store review and an extra stack.

## More Information

Backfilled on 2026-03-26 from the code and converted to MADR on 2026-12-06. Evidence: `unlimitade-storage/package.json` (first added 2026-03-26), `unlimitade-storage/PLAN.md` (Approach 1, "Current", and Phase 2 for a split API), `unlimitade-storage/AGENTS.md`. The repository history starts on 2026-03-26, so the decision may be older. The original reasoning was not recorded; points marked (inferred) are reconstructed.

The Next.js major version has breaking changes compared with older releases (`unlimitade-storage/AGENTS.md`). Upgrades need care.
