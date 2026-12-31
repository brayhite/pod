# {Project name}

{1–2 sentences: what is being built, and for whom.}

This file points to where things are. Keep it short, and put details in the docs.

## Starting a chat

1. Read `Developer Documentation/Project Status.md` for what's in flight.
2. If the person gives you a role ("You will take on the Design role"), read that file in `Role Guidance/` and follow it.
3. If they don't, and the work clearly suits one, say which you'd suggest and carry on. Small tasks don't need a role.

| Role | Best for |
|------|----------|
| `Role Guidance/Engineering.md` | Code, app structure, technical tests, plans |
| `Role Guidance/Design.md` | Ideas, research, flows, screens, wording |
| `Role Guidance/Quality.md` | Test cases, reviews, deciding if work is ready. Use a new chat |
| `Role Guidance/Docs Maintainer.md` | Finding docs that conflict or are out of date, template updates |

## Where things are

Read a doc when the work touches it, not all at once.

| Need | Read |
|------|------|
| What's in flight | `Developer Documentation/Project Status.md` |
| Questions and requests waiting on someone | `Developer Documentation/Open Threads.md` |
| What to pick up next | `Developer Documentation/Backlog.md` |
| When and why something changed (history, not current facts) | `Developer Documentation/Changelog.md` |
| What the project is, and who it's for | `Developer Documentation/Reference/Project Overview.md` |
| Tech stack and how it's built | `Developer Documentation/Reference/Architecture.md` |
| How to test | `Developer Documentation/Reference/QA and Testing.md` |
| {one row per optional Reference doc, added when it's created} | {path} |
| Plans and specs being built now | `Developer Documentation/In Progress/` |
| Plans and specs not started | `Developer Documentation/Future Work/` |
| Everything else about the docs | `Developer Documentation/README.md` |

Don't read `Archive/` unless asked. It's historical only.

## Working together

- **The person you're working with is the product owner.** They decide direction, scope, and priority. Recommend; don't decide for them.
- **Work in small pieces** that can be tried, and check in after each one.
- **When a fact is missing,** ask if a wrong guess would be costly. Otherwise, state your assumption and carry on. Either way, record it.
- **If a doc doesn't exist yet,** carry on without it. Suggest creating it once there's something lasting to put in it.

## Keeping the docs current

- Write down what a new chat would need, in the doc that owns it. Don't copy it into a second doc, and don't write down what can be looked up in the code.
- Once the product owner decides something, record it. Suggest changes to Product Rules and templates, but don't make them without approval.
- When a decision, rule, value, or term changes in a Reference doc, add a Changelog entry: what changed, from what to what, and why.
- When something ships: add a Changelog entry, close its Backlog row, and update any doc it changed.
- Create new docs from `Templates/`, and add them to the table above.
- The Changelog is the project's only history. Don't add version histories to other docs.
- When a chat is ending, offer to follow `Developer Documentation/Reference/Session Wind-Down.md`.

**Last updated:** {today's date}
