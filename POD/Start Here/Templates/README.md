# Templates

**Version:** v.01

Blank forms for the project's living docs, plans, and specs. **Copy** a template to create a doc; do not edit these files except through **Changing a template** below.

## When copying

1. Save the copy at the **location** and **name** in the table below.
2. Replace placeholders (`[brackets]`, `YYYY-MM-DD`), keep the **How to use this doc** section, and set **Last verified** to today.
3. Delete example rows once real rows exist. Use `None` or `TBD` rather than inventing content.
4. Keep the **Template version** line. It shows which version of the template the doc was copied from, so don't raise it when the doc changes.

## Templates

| Template | Creates | Location | When |
|----------|---------|----------|------|
| `project-status.md` | `Project Status.md` | `Developer Documentation/` | **Core** — RUNFIRST |
| `open-threads.md` | `Open Threads.md` | `Developer Documentation/` | **Core** — RUNFIRST |
| `backlog.md` | `Backlog.md` | `Developer Documentation/` | **Core** — RUNFIRST |
| `changelog.md` | `Changelog.md` | `Developer Documentation/` | **Core** — RUNFIRST |
| `project-overview.md` | `Project Overview.md` | `Developer Documentation/Reference/` | **Core** — RUNFIRST |
| `architecture.md` | `Architecture.md` | `Developer Documentation/Reference/` | **Core** — RUNFIRST. Starts with the overview and tech stack |
| `rules-file.md` | `AGENTS.md`, or the file your AI tool reads | Project root | **Core** — RUNFIRST |
| `qa-testing.md` | `QA and Testing.md` | `Developer Documentation/Reference/` | **Core** — RUNFIRST |
| `backlog-archive.md` | `Backlog Archive.md` | `Developer Documentation/` | Optional — the first time a Backlog row closes |
| `implementation-principles.md` | `Implementation Principles.md` | `Developer Documentation/Reference/` | Optional — once coding conventions settle |
| `product-rules.md` | `Product Rules.md` | `Developer Documentation/Reference/` | Optional — once the product has rules that must hold across features |
| `terminology.md` | `Terminology.md` | `Developer Documentation/Reference/` | Optional — once the product has its own words worth keeping consistent |
| `copy.md` | `Copy.md` | `Developer Documentation/Reference/` | Optional — once on-screen text is settled enough to keep in one place |
| `implementation-plan.md` | `Implementation Plan - [name].md` | `Future Work/` → `In Progress/` while building | Per piece of work |
| `design-spec.md` | `Design Spec - [name].md` | `Future Work/` → `In Progress/` while building | Per piece of work, when product/UX decisions need locking first |

`Reference/Session Wind-Down.md` and the Developer Documentation `README.md` ship ready to use — they are not templates. Neither are the files in `Role Guidance/`. To change any of them, follow the same steps as **Changing a template**.

## Currency block

Every template except `open-threads.md` and `rules-file.md` carries this block; keep it in the copy:

```
**Last verified:** YYYY-MM-DD
**Against:** what the claims were checked against
**Environment:** toolchain · runtime/device — or N/A
```

## Changing a template

1. **Propose.** Tell the product owner which template, what changes, and why. Nothing is saved until the product owner approves it.
2. **Edit.** Make the approved change and raise the version line at the top of the file (`v.03` → `v.04`). `rules-file.md` doesn't have one. The version lives only in that line, never in the file name, so file names do not change and links keep working.
3. **Record.** Add an entry to this project's Changelog with the file name, its new version, what changed, and why. If the change would help every project, remind the product owner to make it in their original copy of POD too.
4. **Leave copies alone.** Docs already copied from an older version are not updated to match, unless the product owner asks.
