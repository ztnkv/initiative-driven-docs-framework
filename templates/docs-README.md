---
title: Project Documentation — Overview
status: living
created: YYYY-MM-DD
updated: YYYY-MM-DD
authors: [Your Name]
type: readme
language: en
---

# Documentation

This folder follows the [Initiative-Driven Documenting](https://github.com/ztnkv/initiative-driven-docs-framework) framework.

## Navigation

- **[`glossary.md`](./glossary.md)** — shared vocabulary used across all initiatives
- **[`TIMELINE.md`](./TIMELINE.md)** — chronological register of every initiative with its current status
- **`YYYY-MM-DD-<name>/`** — one folder per initiative, dated by start date

## How to read this

- **To understand the current state of the project** — open `TIMELINE.md` and go to the most recent `in-progress` or `approved` initiative
- **To understand why something was decided** — open the relevant initiative folder and read its `journal.md` and `decisions/` folder
- **To understand a term** — check `glossary.md` first

## How to start a new initiative

1. Pick a short `kebab-case` name and today's date
2. `mkdir docs/YYYY-MM-DD-<name>/`
3. Copy starter files from the framework's `templates/` folder
4. Append a row to `TIMELINE.md`
5. Commit

---

## Initiative statuses

```
planned → in-progress → approved → (optionally) superseded
```
