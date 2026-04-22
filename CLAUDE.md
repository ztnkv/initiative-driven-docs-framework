# CLAUDE.md — instructions for AI agents working on THIS repository

This file is for AI agents working on **this** repository — the Initiative-Driven Documenting framework itself.

For the template to place in *your own* project when adopting the framework, see [`templates/CLAUDE.md`](./templates/CLAUDE.md).

---

## About this repo

**Initiative-Driven Documenting** is a lightweight documentation framework for solo developers and small teams collaborating with AI agents. Documentation is organized by initiatives (dated folders) rather than by document type.

The framework is described in full in [`README.md`](./README.md).

## Language

- **All content in this repo is in English.** This includes the README, CLAUDE.md, LICENSE, all templates, and any future docs.
- Do not add translations inline. If translations are ever needed, they'll be separate files under a `translations/` folder.

## Editing rules

1. **README.md is the source of truth for the framework.** Any change to conventions, structure, or philosophy must be reflected there first, then mirrored in templates and this file as needed.
2. **Templates mirror the conventions described in README.md.** If README says front-matter has fields X, Y, Z — templates must have exactly X, Y, Z.
3. **Keep it lightweight.** The selling point of this framework is its minimalism. Resist the temptation to add new required artifacts, new required fields, or new rules. Additions should be clearly marked as optional.
4. **No emojis in files unless a user explicitly asks.** The README is plain and professional.
5. **When introducing a new concept, add it to the FAQ or a dedicated section — never leave a term undefined.**

## Commit style

- One concept per commit where possible
- Subject line: imperative mood, ≤72 chars ("Add ADR template", not "Added an ADR template")
- Body: explain the *why*, not the *what* (the diff shows the what)

## Do NOT

- Do not add CI configuration, package.json, or any build tooling — this repo is content-only
- Do not add language-specific examples (Python/JS/Go/etc.) — the framework is language-agnostic
- Do not add framework-specific examples (Next.js, Django, etc.) — same reason
- Do not rename `CLAUDE.md` — it's a recognizable convention for AI-agent instructions

## If the user asks for changes

- First confirm which file is authoritative for what they're changing (usually README.md)
- Propose the change there, then ask whether to propagate to templates and this file
- Templates should never diverge silently from README conventions

---

Last updated: 2026-04-22
