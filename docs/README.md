# Unlimitade Storage: documentation index

**Last updated:** 2026-12-05

This folder holds the docs-as-code set for the repository. The app itself is the Next.js project in `unlimitade-storage/`.

## What is in each folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs) in Nygard style, with an index and a blank template. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirement, design, code, tests and status. |
| [components/](components/) | Older component notes that were already in this folder. Left unchanged. |

## Existing documents outside this folder

These files were already in the repository. This docs set links to them and does not copy them.

- [../README.md](../README.md): project overview, setup steps, user manual and roadmap.
- [../ARCHITECTURE.md](../ARCHITECTURE.md): short architecture map with a directory table and entry points.
- [../CLAUDE.md](../CLAUDE.md): command and convention notes for tools.
- [../unlimitade-storage/PLAN.md](../unlimitade-storage/PLAN.md): the original build plan, with the options that were compared. The ADRs cite it.
- [../unlimitade-storage/AGENTS.md](../unlimitade-storage/AGENTS.md): warning that this Next.js version has breaking changes compared with older releases.

## Docs as code

These rules apply to every change in this repository.

1. **Docs live in the repo.** They sit next to the code they describe. Keep them in Markdown.
2. **Diagrams use Mermaid.** Put diagrams in the Markdown file, not as image files.
3. **Same pull request.** A change to behaviour, structure or configuration updates the matching docs in the same pull request as the code.
4. **New decisions get a new ADR.** Do not rewrite an accepted ADR. If a decision changes, write a new ADR that supersedes the old one, and set the old status to `superseded by ADR-NNNN`.
5. **Requirements are traced.** Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md), with its design, code and test links.
6. **Links must work.** Repo paths in backticks must exist. Check links when you move a file.

## Where to start

- New to the project: read [architecture/01-introduction-and-goals.md](architecture/01-introduction-and-goals.md), then [architecture/05-building-block-view.md](architecture/05-building-block-view.md).
- Making a design choice: check the [ADR index](adr/README.md) first.
- Checking what is built: check the [traceability matrix](requirements/traceability-matrix.md).
