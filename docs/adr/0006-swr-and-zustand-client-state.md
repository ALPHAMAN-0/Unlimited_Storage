# ADR-0006: Use SWR for server data and Zustand for upload progress

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The pages show lists of files and folders that come from the API. The lists need caching, revalidation after changes and a simple loading state. Upload progress is different. It is changed many times during an upload, and the floating progress panel and the drop zone both read it. The client code is in `unlimitade-storage/src/hooks` and `unlimitade-storage/src/stores/upload-store.ts`. The README and `ARCHITECTURE.md` list SWR and Zustand under state.

## Decision
We use SWR for data fetched from the API, in hooks such as `unlimitade-storage/src/hooks/use-files.ts`. We use a Zustand store for upload progress and the list of uploads.

## Alternatives Considered
### Alternative 1: TanStack Query
- **Pros**: Similar caching and mutations, a larger feature set.
- **Cons**: More API surface to learn.
- **Why not**: The repo does not compare it (inferred).

### Alternative 2: Redux Toolkit for all state
- **Pros**: One store for all state.
- **Cons**: More boilerplate for a small app.
- **Why not**: The repo does not compare it (inferred). The app uses a store for one concern only.

### Alternative 3: React context and useState only
- **Pros**: No extra library.
- **Cons**: Upload progress would need prop passing or a context (inferred). Cache logic is hand-written.
- **Why not**: The repo does not compare it (inferred).

## Consequences
### Positive
- Lists refresh after a mutation with `mutate`.
- Upload progress updates do not need a React context provider.

### Negative
- Two state libraries to learn.
- SWR keys are plain URL strings, so a typo in a key is not caught by the compiler.

### Risks
- Cache keys for folder views include the folder ID in the URL. A change to the API path needs updates in each hook.
