# Templates

Blank forms for the project's living docs, plans, and specs. **Copy** a template to create a doc; do not edit these files except through **Changing a template** below.

## When copying

1. Save the copy at the **location** and **name** in the table below.
2. Replace placeholders (`[brackets]`, `YYYY-MM-DD`), keep the **How to use this doc** section, and set **Last verified** to today.
3. Delete example rows once real rows exist. Use `None` or `TBD` rather than inventing content.
4. Keep the **Template version** line. It shows which version the doc was copied from.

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

`Reference/Session Wind-Down.md` and the Developer Documentation `README.md` ship ready to use — they are not templates. Neither are the files in `Role Guidance/`.

## Currency block

Every template except `open-threads.md` and `rules-file.md` carries this block; keep it in the copy:

```
**Last verified:** YYYY-MM-DD
**Against:** what the claims were checked against
**Environment:** toolchain · runtime/device — or N/A
```

## Changing a template

1. **Propose.** Tell the product owner which template, what changes, and why. Nothing is saved until the product owner approves it.
2. **Edit.** Make the approved change and raise the version line at the top of the template (`v.03` → `v.04`). The version lives only in that line, never in the file name, so file names do not change and links keep working.
3. **Record.** Add the change to that date's row in **Version History** below. Add a new row only if the date doesn't have one yet.
4. **Leave copies alone.** Docs already copied from an older version are not updated to match, unless the product owner asks.

## Version History

Newest first. One row per date. If more changes are approved on a date that already has a row, add them to that row, separated by `<br>`. Start each change with the template name and its new version.

| Date | Notes |
|------|-------|
| 2026-12-27 | **`open-threads.md`, `rules-file.md`** (v.01): New core templates. Open Threads is one list of questions and requests waiting on the product owner or a role.<br>**`project-status.md`** (v.04): Drops the Agents table; Now gains Where it stands and Next step.<br>**`architecture.md`** (v.05): Now a core doc, with a Tech stack section.<br>**`implementation-plan.md`, `copy.md`** (v.06; v.02): Point at Open Threads and roles instead of agents and handoffs.<br>**Agent Instructions, Agent Handoff** (Removed): Replaced by the files in `Role Guidance/` and by Open Threads.<br>**This README**: Version History has two columns, Date and Notes. The Approved by column is removed, because every change needs the product owner's approval before it's saved. |
| 2026-12-25 | **Agent Instructions, Agent Handoff** (v.07; v.04): The project rules file example is now `AGENTS.md` instead of tool-specific files. The Agent Instructions history section is dated, with one entry per date.<br>**This README**: Version History has one row per date. Earlier rows that shared a date were merged. |
| 2026-12-01 | **`project-overview.md`** (v.02): Rewritten as a one-page introduction: What it is, Who it's for, How it works, What you can do, What matters most, Platform, and Not for now. Removed Key surfaces, Constraints, Terminology, and Product rules and edge cases: rules move to Product Rules, terms to Terminology, technical constraints to Architecture, and screen detail to design specs.<br>**`product-rules.md`, `terminology.md`, `copy.md`** (v.01): New optional templates. Product Rules holds the rules users can rely on across features, each with a *Why:*. Terminology holds the product's words. Copy holds on-screen text: what it should say, its string key, and what the code shows today.<br>**`implementation-principles.md`** (v.03): The rules apply to all code; known gaps are listed in Architecture → Known constraints. Invariants and UI and interaction point at Product Rules for what users rely on. Conventions points at Terminology and Copy.<br>**`architecture.md`** (v.04): "Not this doc" points product rules at Product Rules.<br>**`design-spec.md`, `project-status.md`, `changelog.md`, `qa-testing.md`, `implementation-plan.md`** (v.03; v.03; v.03; v.02; v.05): Product rules point at Product Rules instead of Project Overview. The design spec's ship list and Copy note, the changelog's lasting-rule line, and the plan's evergreen doc list name the new docs.<br>**This README**: Added the three new templates to the table. |
| 2026-10-14 | **`architecture.md`** (v.03): Known constraints is a table. Each row cites a Backlog row or says why it's accepted; the Backlog row's notes say the plan updates the Architecture row. "Principle not met" rows mark known gaps against Implementation Principles. |
| 2026-10-12 | **Agent Instructions, Agent Handoff** (v.06; v.03): Files renamed to `agent-instructions.md` and `agent-handoff.md` to match the other templates. The version is kept only in the **Template version** line. **Changing a template** now says versions never go in file names.<br>**This README**: **Changing a template**: the two agent templates are renamed when their version goes up, and links to them are updated. Other file names stay the same.<br>**Agent Instructions** (v.06): File renamed from `Agent Instructions Template v.03.md` to `Agent Instructions Template v.06.md` to match its version. |
| 2026-10-11 | **`decisions.md`** (Removed): Decisions retired. Its rows moved to Project Overview, Architecture, and Implementation Principles.<br>**`implementation-plan.md`** (v.04): The evergreen doc list drops Decisions and adds Implementation Principles.<br>**`architecture.md`, `implementation-principles.md`** (v.02): "Not this doc" points to the Changelog instead of Decisions. Each rule gets a one-line *Why:*.<br>**`design-spec.md`, `project-status.md`, `changelog.md`** (v.02): References to Decisions now point to Architecture or Implementation Principles.<br>**`implementation-plan.md`** (v.03): Every plan ends with an **Update evergreen docs** phase: outline the changes, get the product owner's approval, then merge. Added **Evergreen doc changes** to collect them during the build; the intro now points there instead of writing to the docs mid-build. |
| 2026-10-10 | **Agent Instructions** (v.06): Agents that review work check it against the Reference docs and cite the doc a change conflicts with. Added a Docs line to the QA scope example.<br>**`implementation-plan.md`** (v.02): Lasting rules, values, and terms go in evergreen docs and are linked. Added Deviations from Spec. Each phase states its outcome, how it is validated, and whether validation must finish first. Test split into QA Code Review, Automated Testing, and Manual Testing.<br>**All templates** (v.01; Agent Handoff v.03; Agent Instructions v.05): Added a **Template version** line under each title. The two agent templates keep their existing numbers.<br>**Agent Instructions** (v.05): Moved this template's own Version History into this table. The template's history section now starts each new agent file's own history instead.<br>**This README**: Added **Changing a template** and this history. Template changes were previously to be noted in `How to POD.md`, which is not part of this project. |
| Before 2026-10-10 | **Agent Instructions** (v.04): Handoff template is in `Templates/`; session wind-down is `Developer Documentation/Reference/Session Wind-Down.md`.<br>**Agent Instructions** (v.03): Read Project Status and the doc map first; fixed rules-file and handoff-template names; added Documentation discipline example and Session Continuity section.<br>**Agent Instructions** (v1.0): Initial template. |
