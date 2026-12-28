# RUNFIRST

One-time setup for a new project. The goal is to get from an idea to the first piece of work quickly, with enough written down that any later chat can pick up from the docs.

If the person asks for something outside these steps, say so and ask whether to continue setup.

## 1. Read

- The person's prompt, plus any files they added to this folder. Read those files, but don't change them. Where they conflict with this doc, follow them.
- `Templates/README.md`, for what each doc is and where it goes.

If an expected folder is missing, create it. If a template is missing, say which one before continuing.

If there is no idea to work from, ask for one sentence about what they want to make, and wait.

## 2. Play it back

Send **one** message, before creating any files, with:

1. **What I understand:** what it is, who it's for, and the problem it solves, in 2–3 sentences.
2. **What I'm assuming:** the platform, the tech stack, what's left out for now, and anything else you filled in yourself.
3. **Questions:** five at most, each with a suggested answer. Ask only when the answer would change what gets built first or would be costly to change later. Ask none if the idea is clear enough.
4. **First step:** your recommendation and one alternative, chosen per "Choosing the first step".

End by telling them they can reply "go" to accept your suggestions, or tell you what to change. Then wait.

The person can change the pace:

- **"Just go":** send the playback without questions, then continue without waiting.
- **"Interview me first":** ask about goals, audience, features, tech, and constraints over a few short rounds, then send the playback.

### Choosing the first step

Start from the biggest unknown, not from a fixed order. Complexity decides how small the step should be.

| Biggest unknown | First step | Role |
|---|---|---|
| Is this the right idea, or does it already exist? | Ideate: a short look at alternatives, then 2–3 directions to choose from | Design |
| Will it make sense and feel right to use? | A design, or a prototype someone can click through | Design |
| Can it be built this way? | A small technical test | Engineering |
| How do several parts fit together? | A short plan, then its first part | Engineering |
| Nothing major | The smallest version someone can use | Engineering |

Offer one option that makes something to try right away and one that designs or plans first. Whichever it is, it should be small enough to finish in one session and end with something the person can react to.

## 3. Create the docs

Copy each core template to the name and location given in the Templates README. Keep entries short, and use `TBD` rather than inventing. Record what the person told you as fact, and mark what you filled in yourself as `Assumption:`.

| Doc | What to write at setup |
|---|---|
| Project Overview | Every section, from the playback |
| Architecture | **Overview** and **Tech stack**. Put `TBD` in the other sections until there is something to describe |
| QA and Testing | How to run tests, if known, and 3–5 checks that matter for this project |
| Backlog | The first step, plus any features or bugs the person named. Mark the first step `Now` and `in progress` |
| Project Status | One **Now** row, for the first step |
| Open Threads | Questions still unanswered. Assumptions that would be costly to get wrong go here, for the product owner to confirm |
| Changelog | One entry dated today: set up with POD RUNFIRST {latest version in this file's Version History}, and what the project is |

Don't create optional docs, plans, or specs unless the person asked for them or the first step is to write one.

## 4. Create the rules file

Use `Templates/rules-file.md` as the starting point. Never fill in or edit the template itself.

- **The project has no rules file:** copy the template to the project root and name the copy `AGENTS.md`, or the file your AI tool reads if that isn't `AGENTS.md`. Use the exact file name the tool expects. Then fill in the copy.
- **It already has one** (such as `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, or files in `.cursor/rules/`): copy the template's contents into it under a "POD" heading, lower the other headings one level to fit, and fill them in there. Leave the existing contents alone.

If the project has no name yet, or it's called "Start Here", "New Project", "Unknown", or similar, write `{project_name}` wherever the name goes. Add an Open Threads row for the product owner to choose one.

## 5. Start

1. In a few lines, say what you created and which doc to read first. Mention that they can assign a role in any chat by saying "You will take on the Engineering role" (or Design, or Quality).
2. Move this file to `Archive/`.
3. Take on the role for the agreed first step by reading its file in `Role Guidance/`, and begin the work in this chat.

## Version History

Newest first, one row per date. If more changes are made on a date that already has a row, add them to that row and update its version number.

| Date | Notes |
|------|-------|
| 2026-12-27 | **v.07:** Rewritten around one playback message, then straight into the first piece of work. Basic and advanced are replaced by "just go" and "interview me first". Agent instructions and handoffs are replaced by Role Guidance and Open Threads. The rules file is a template. Architecture is a core doc. Version histories are tables. |
| 2026-12-25 | **v.06:** General wording instead of a specific AI tool; `AGENTS.md` as the default rules file; one version history entry per date. |
| 2026-12-01 | **v.05:** One-page Project Overview; Product Rules, Terminology, and Copy added as optional docs. |
| 2026-09-27 | **v.04:** Paths updated for the current folders. |
| 2026-09-26 | **v.03:** Templated core docs, Session Wind-Down, and a short rules file. |
| 2026-02-16 | **v.02:** Clearer instructions for getting started. |
| 2025-12-26 | **v.01:** Created. |
