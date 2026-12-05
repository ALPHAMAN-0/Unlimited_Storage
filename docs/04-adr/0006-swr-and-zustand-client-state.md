---
status: accepted
date: 2026-03-26
decision-makers: project maintainers
---

# Use SWR for server data and Zustand for upload progress

## Context and Problem Statement

The pages show lists of files and folders that come from the API. The lists need caching, revalidation after changes and a simple loading state. Upload progress is different: it changes many times during an upload, and the floating progress panel and the drop zone both read it. Which client state tools should the app use?

## Decision Drivers

* Lists refresh after a change without manual wiring.
* Progress updates should not need a context provider.
* Few libraries to learn.

## Considered Options

* SWR for data fetched from the API, and Zustand for upload progress
* TanStack Query
* Redux Toolkit for all state
* React context and `useState` only

## Decision Outcome

Chosen option: "SWR for data fetched from the API, and Zustand for upload progress", because SWR gives caching and revalidation for lists, and a small Zustand store shares the progress between the drop zone and the panel. SWR is used in hooks such as `unlimitade-storage/src/hooks/use-files.ts`. The Zustand store is `unlimitade-storage/src/stores/upload-store.ts`.

### Consequences

* Good, because lists refresh after a mutation with `mutate`.
* Good, because upload progress updates do not need a React context provider.
* Bad, because two state libraries must be learned.
* Bad, because SWR keys are plain URL strings, so a typo in a key is not caught by the compiler.

### Confirmation

The hooks in `unlimitade-storage/src/hooks` call `useSWR` with API URLs, and `unlimitade-storage/src/stores/upload-store.ts` is the only global store. A third global state library would need a new decision.

## Pros and Cons of the Options

### TanStack Query

* Good, because it has similar caching and mutations, and a larger feature set.
* Bad, because it has more API surface to learn.
* Neutral, because the repository does not compare it (inferred).

### Redux Toolkit for all state

* Good, because one store holds all state.
* Bad, because it adds boilerplate for a small app.
* Neutral, because the repository does not compare it (inferred). The app uses a store for one concern only.

### React context and `useState` only

* Good, because it needs no extra library.
* Bad, because upload progress would need prop passing or a context, and the cache logic would be hand-written (inferred).
* Neutral, because the repository does not compare it (inferred).

## More Information

Backfilled on 2026-03-26 from the code and converted to MADR on 2026-12-06. Evidence: `unlimitade-storage/src/stores/upload-store.ts` (first added 2026-03-26), `unlimitade-storage/src/hooks/use-files.ts`, `README.md` and `ARCHITECTURE.md` (state libraries). The repository history starts on 2026-03-26, so the decision may be older. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Cache keys for folder views include the folder ID in the URL. A change to the API path needs updates in each hook.
