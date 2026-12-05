---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The repository has design notes in `unlimitade-storage/PLAN.md` and a short architecture map in `ARCHITECTURE.md`, and none of them records each decision with its alternatives and consequences. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must be reviewable with the code they change.
* A record must show the options that were considered, not only the result.
* The format must be plain text that renders on GitHub.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record. The checker in the [Docs as Code guide](../01-docs-as-code/README.md#checking-the-docs) checks the index and the required headings.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short.
* Bad, because it has no section for the options that were rejected, and no front matter for status and date (inferred from the format).

### A wiki page outside the repository

* Good, because it is easy to edit.
* Bad, because it is separate from the code and is not reviewed with the code changes (inferred).

### No written records

* Good, because it costs nothing.
* Bad, because the reasons for the design are lost.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the first commit that adds `docs/adr/` (commit `2248334`, 2026-12-05), `unlimitade-storage/PLAN.md`, `ARCHITECTURE.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The old file was in `docs/adr/` and is not kept.

MADR: https://adr.github.io/madr/
