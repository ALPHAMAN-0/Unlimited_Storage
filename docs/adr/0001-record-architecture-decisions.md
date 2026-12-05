# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date this record set was written, and the repo had no ADR folder before it.

## Context
The repository has design notes in `unlimitade-storage/PLAN.md`, a short architecture map in `ARCHITECTURE.md` and component notes in `docs/components/`. None of them records each decision with its alternatives and consequences. The app has several choices that shape later work: the framework, the storage model and the sign-in method. Future changes need to know why these choices were made.

## Decision
We record architecture decisions as ADRs in `docs/adr/`, using the Nygard format from adr.github.io, numbered from 0001.

## Alternatives Considered
### Alternative 1: Keep the decisions in the existing plan file
- **Pros**: One file. Already exists.
- **Cons**: The plan mixes options and decisions. It is not updated as decisions change.
- **Why not**: The plan is a comparison of approaches, not a record of accepted decisions (`unlimitade-storage/PLAN.md`).

### Alternative 2: Use a wiki or issue tracker
- **Pros**: Easy to edit.
- **Cons**: Separate from the code. Not reviewed in pull requests.
- **Why not**: The rules in `docs/README.md` keep docs in the same repository and the same pull request as the code. The repo does not say why an external tool was rejected (inferred).

## Consequences
### Positive
- Decisions are reviewed in pull requests with the code they affect.
- New contributors can see the reasons for the main choices.

### Negative
- Every structural change needs an ADR, which adds a small amount of work.

### Risks
- ADRs go stale if the team does not write a superseding ADR when a choice changes.
