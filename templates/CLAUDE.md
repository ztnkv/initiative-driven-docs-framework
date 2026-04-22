# CLAUDE.md — instructions for AI agents working on this project

> Copy this file to your project root and adapt the sections marked `<<<>>>`. Remove this note once adapted.

## About this project

<<<Briefly describe what the project is. One or two sentences. Example:>>>
`<Project Name>` — `<one-line description>`. `<Tech stack.>`

Source of truth for current work: the most recent initiative under [`docs/`](./docs/) with status `in-progress`, or the most recent `approved` one. Chronological register: [`docs/TIMELINE.md`](./docs/TIMELINE.md).

## Documentation framework

This project uses the [Initiative-Driven Documenting](https://github.com/ztnkv/initiative-driven-docs-framework) framework. Summary:

- Documentation is organized by **initiatives** — dated folders `docs/YYYY-MM-DD-<kebab-name>/`
- Each initiative is self-contained: `README.md`, `journal.md`, main artifact (e.g. `vision.md`, `rfc.md`), optional `decisions/` for ADRs
- Global layer: `docs/README.md`, `docs/glossary.md`, `docs/TIMELINE.md`
- `glossary.md` is updated in the **same commit** that introduces a new term
- `TIMELINE.md` is updated in the **same commit** that creates or closes an initiative

Full framework docs: https://github.com/ztnkv/initiative-driven-docs-framework

## Language

<<<Define the project's language policy. Example:>>>

- **Communication with the user** — `<e.g. Russian>`
- **Document content** — `<e.g. Russian (canonical)>`
- **Identifiers** (folder names, file names, YAML keys, ADR slugs, code) — **English**, `kebab-case`
- **Glossary** — bilingual by structure: term in English, definition in the canonical content language
- **Translations** to other languages — deferred until a public release requires them

## When the user starts a new initiative

1. Confirm the initiative name (`kebab-case`) and start date (usually today)
2. Create `docs/YYYY-MM-DD-<name>/` with:
   - `README.md` (goal, status `in-progress`, list of expected artifacts)
   - `journal.md` with the first dated entry
3. Append a row to [`docs/TIMELINE.md`](./docs/TIMELINE.md)
4. As work unfolds, fill in artifacts. Any new term → [`docs/glossary.md`](./docs/glossary.md) in the same commit.

## Editing conventions

- Front-matter on every Markdown file (`title`, `status`, `created`, `updated`, `authors`, `type`, `language`)
- Initiative folder names: `YYYY-MM-DD-<kebab-name>/`
- File names: lowercase, `kebab-case.md`; numeric prefix `NNNN-` only for ADRs in `decisions/`
- Initiative statuses: `planned → in-progress → approved → superseded`

## Private material

For notes that should not ship publicly — use `.docs-local/` (in `.gitignore`). **Default stance: everything in `docs/` is public.**

## Project-specific notes

<<<Add any project-specific instructions here: coding conventions, review process, restricted folders, deployment notes, etc.>>>
