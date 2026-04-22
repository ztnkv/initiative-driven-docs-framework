# Initiative-Driven Documenting

> A lightweight documentation framework for solo developers and small teams building products with AI agents. Knowledge is organized by **initiatives** — focused, dated units of work — instead of by document type.

---

## TL;DR

```
docs/
├── README.md                       # Navigation guide
├── glossary.md                     # Shared vocabulary
├── TIMELINE.md                     # Chronological register of all initiatives
│
├── 2026-04-22-initial-vision/      # One initiative = one folder
│   ├── README.md                   # What this initiative is about
│   ├── vision.md                   # Main artifact
│   ├── journal.md                  # Living log of how we got here
│   └── decisions/                  # ADRs born in this initiative
│       └── 0001-storage-sqlite-only.md
│
├── 2026-05-10-auth-system/
│   ├── README.md
│   ├── rfc.md
│   └── journal.md
│
└── 2026-06-03-...
```

One folder per unit of work. Alphabetical sort = chronological order. Everything about one topic stays together.

---

## Why

Most documentation conventions are **type-driven**: separate top-level folders for `vision/`, `adr/`, `rfc/`, `specs/`, `notes/`. The theory is that everyone can find everything by its shape.

In practice, when you're working on one focused thing, you want everything about *that thing* in one place — the goal, the decisions, the journal, the open questions, the rejected alternatives. Type-driven structure scatters a single train of thought across five folders. Six months later, nobody can reconstruct *why* a decision was made without an archeology dig.

**Initiative-driven** structure solves this: one folder per unit of work, dated, self-contained. When the initiative closes, it becomes an archive you can read end-to-end without a scavenger hunt.

### Sweet spots

Initiative-Driven Documenting is a particularly good fit when:

- You work solo or in a small team where everyone touches everything
- You collaborate with AI agents that benefit from loading a single coherent context
- Your work has distinct planning cycles (vision rounds, architecture spikes, big refactors)
- You want your documentation to double as project memory and onboarding material
- You're tired of stale `docs/architecture.md` that nobody updates because it belongs to no one in particular

### Where it's not ideal

- Very large organizations where a single document might be owned and maintained by a dedicated team for years — traditional type-driven structures scale better for institutional docs
- Pure reference manuals (API docs, CLI reference) — use specialized tooling for those

---

## Core concept: the initiative

An **initiative** is a focused stretch of work with a beginning, middle, and end. Examples:

- "Figure out what the product should be" — a *vision* initiative
- "Design the authentication system" — an *architecture* initiative
- "Decide between Postgres and SQLite" — a *decision* initiative
- "Plan Q2 roadmap" — a *planning* initiative
- "Investigate why latency spiked in week 38" — an *investigation* initiative

Each initiative lives in its own folder. The framework defines the *container*, not the content — you choose the artifacts that fit the initiative type.

---

## Structure

### Global layer (top-level `docs/`) — minimal

- **`README.md`** — navigation guide: how to read this folder, what lives where
- **`glossary.md`** — terms used across initiatives; single source of truth for vocabulary
- **`TIMELINE.md`** — chronological register of every initiative and its status

### Domain layer — one folder per initiative

Inside `docs/YYYY-MM-DD-<kebab-name>/`, you put whatever artifacts make sense for that particular piece of work. Typical artifacts:

- `README.md` — what this initiative is, its goal, current status, what's inside
- `vision.md` / `rfc.md` / `plan.md` — the main artifact, depending on type
- `journal.md` — a living log of the work, in reverse-chronological order
- `decisions/NNNN-<kebab>.md` — ADRs produced during this initiative

The framework deliberately does not prescribe a fixed artifact set. An architecture spike might have `rfc.md` + `decisions/`. A retrospective might have only `journal.md` + `README.md`. Pick what fits.

---

## Conventions

### Folder naming

```
YYYY-MM-DD-<kebab-name>/
```

- **Date** — when work on this initiative started (not when it finished)
- **Kebab-name** — short, descriptive, lowercase with hyphens
- Alphabetical sort gives you chronological order for free

Good: `2026-04-22-initial-vision/`, `2026-07-03-auth-rewrite/`, `2026-09-11-payment-provider-research/`

Avoid: dateless folders, `YYYYMMDD` (no separators), camelCase, spaces.

### File naming

- Lowercase `kebab-case.md`
- Numeric prefix `NNNN-` is reserved **only** for ADRs inside `decisions/`
- Keep names short; the folder provides the context

### Front-matter

Every Markdown file starts with a YAML front-matter block:

```yaml
---
title: Initial Vision — product vision
status: in-progress
created: 2026-04-22
updated: 2026-04-22
authors: [Your Name]
type: vision
language: en
---
```

| Field      | Purpose                                                              |
| ---------- | -------------------------------------------------------------------- |
| `title`    | Human-readable title                                                 |
| `status`   | Lifecycle state (see below)                                          |
| `created`  | ISO date, never changes                                              |
| `updated`  | ISO date, bumped on every meaningful edit                            |
| `authors`  | List of contributors                                                 |
| `type`     | Free text. Conventional: `readme`, `vision`, `journal`, `rfc`, `adr`, `glossary`, `timeline`, `plan` |
| `language` | ISO code; one canonical language per file                            |

### Initiative lifecycle

```
planned → in-progress → approved → (optionally) superseded
```

- **`planned`** — folder exists, goal is stated, work has not started
- **`in-progress`** — actively being worked on
- **`approved`** — final state reached and agreed; the initiative is closed
- **`superseded`** — a later initiative has replaced this one; add a link to the replacement in front-matter

Status lives in the initiative `README.md` front-matter and is mirrored in `TIMELINE.md`.

### TIMELINE maintenance

`TIMELINE.md` is the top-level chronological register. Newest on top. One line per initiative:

```markdown
| Start date | Initiative        | Status      | Link                           |
| ---------- | ----------------- | ----------- | ------------------------------ |
| 2026-05-10 | Auth System       | in-progress | [./2026-05-10-auth-system/]    |
| 2026-04-22 | Initial Vision    | approved    | [./2026-04-22-initial-vision/] |
```

Update `TIMELINE.md` in the **same commit** that creates or closes the initiative. Never out of band.

### Glossary maintenance

`glossary.md` grows with the project. Rule: every new term appearing in an initiative's documents is added to `glossary.md` in the **same commit** that introduces it. This keeps terminology discoverable and prevents the "what does this even mean" tax on future readers (including your future self, and AI agents loading the context cold).

### ADRs (Architecture Decision Records)

ADRs live in `decisions/` inside the initiative that produced them. Filename: `NNNN-short-kebab-name.md`. Numbering is **per-initiative**, starting at `0001-`.

If an ADR becomes load-bearing across multiple initiatives, link to it from `TIMELINE.md` under a dedicated "Key ADRs" section.

---

## Working with AI agents

This framework was born from a project where a single human operator coordinates AI agents. The initiative-driven structure maps naturally to how agents consume context:

- **One initiative folder = one coherent context** an agent can load and reason about end-to-end
- **`glossary.md`** gives agents shared vocabulary, reducing hallucination and misunderstanding
- **`TIMELINE.md`** lets agents orient themselves historically before diving in
- **`journal.md`** inside each initiative captures the *why* of decisions — critical for resumability across sessions

### `CLAUDE.md` (or equivalent)

Place a `CLAUDE.md` at your project root that tells AI agents:

- Where the source of truth for current work lives
- Naming conventions
- How to start a new initiative
- Language policy
- What to do on every new term (add to glossary)

A ready-to-copy template is in [`templates/CLAUDE.md`](./templates/CLAUDE.md). Adapt the project-specific paragraphs at the top and commit.

---

## Starting a new initiative

1. Pick a short `kebab-case` name and today's date
2. Create `docs/YYYY-MM-DD-<name>/`
3. Add `README.md` — purpose, status (`planned` or `in-progress`), list of expected artifacts
4. Add `journal.md` with the first entry
5. Append a row to `docs/TIMELINE.md`
6. Commit

Starter files are in [`templates/`](./templates/).

---

## Language policy

The framework is language-agnostic, but opinionated about consistency:

- **Content** — pick one canonical language per project and stick to it. Avoid multilingual mixing inside a single document.
- **Identifiers** — always English (folder names, file names, YAML keys, ADR slugs, glossary term identifiers, code).
- **Glossary** — bilingual is fine and often useful: term identifier in English, definition in your canonical language.
- **Translations** — defer bilingual content (side-by-side EN/RU/etc.) until you have an external audience that demands it. Maintaining two in-sync versions during internal work is a trap.

---

## Public by default

Recommended stance: your `docs/` folder is public and checked into git. Why:

- Makes the project self-documenting for new contributors (human or AI)
- Creates accountability for the quality of thinking captured
- Forces clarity; private notes tend to drift into vagueness
- Lets you link to decisions from commits, PRs, issues, and Slack without worrying about access

For genuinely private material, use `.docs-local/` (add to `.gitignore`). Use it sparingly — the moment private notes outweigh public ones, you've lost the benefit of the system.

---

## Templates

The [`templates/`](./templates/) folder contains starter files you can copy into your project:

| Template                                                            | Copies to                                 |
| ------------------------------------------------------------------- | ----------------------------------------- |
| [`templates/docs-README.md`](./templates/docs-README.md)             | `docs/README.md`                          |
| [`templates/glossary.md`](./templates/glossary.md)                   | `docs/glossary.md`                        |
| [`templates/TIMELINE.md`](./templates/TIMELINE.md)                   | `docs/TIMELINE.md`                        |
| [`templates/initiative-README.md`](./templates/initiative-README.md) | `docs/YYYY-MM-DD-<name>/README.md`        |
| [`templates/initiative-journal.md`](./templates/initiative-journal.md) | `docs/YYYY-MM-DD-<name>/journal.md`      |
| [`templates/adr.md`](./templates/adr.md)                             | `docs/YYYY-MM-DD-<name>/decisions/NNNN-*.md` |
| [`templates/CLAUDE.md`](./templates/CLAUDE.md)                       | Project root `CLAUDE.md`                  |

A one-liner to bootstrap (run from your project root):

```bash
# Copy the skeleton
curl -sL https://github.com/ztnkv/initiative-driven-docs-framework/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=2 \
    initiative-driven-docs-framework-main/templates
```

Then move files into place: `docs-README.md` → `docs/README.md`, etc.

---

## FAQ

**Q: What if one piece of work takes multiple initiatives?**
A: That's fine. Chain them with links in `README.md` front-matter or a `superseded-by` field. The TIMELINE tells the story.

**Q: What if an initiative spans months?**
A: Use the start date in the folder name. Keep journal entries dated inside the journal.

**Q: Can two initiatives run in parallel?**
A: Yes. Initiatives are content-oriented, not resource-oriented. Two initiatives can be `in-progress` simultaneously.

**Q: Where do I put code?**
A: Not in `docs/`. This framework is for the *knowledge* around code — visions, decisions, plans, journals. Code lives in `src/` or equivalent.

**Q: Do I need `decisions/` in every initiative?**
A: No. Only create `decisions/` when an initiative actually produces ADRs.

**Q: What about tickets, issues, PRs?**
A: Keep them in your issue tracker. Link to them from `journal.md` entries. Don't duplicate.

---

## Origin

Extracted from the [Human Become Operator](https://github.com/ztnkv/human-become-operator) project, where the framework emerged from the need to keep a solo-developer-plus-AI-agents workflow coherent across long planning cycles and multiple session boundaries.

---

## License

[MIT](./LICENSE) — use it, adapt it, fork it, no warranty.
