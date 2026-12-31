# Session Wind-Down

**Version:** v.01

## Goal

Leave a short, durable record of this chat so that the next session has context to keep the work going — even in a new chat or on a different device.

The record lives in existing living docs (mainly `Project Status.md` and `Open Threads.md`). Do not create a separate session log.

---

## How to invoke

**End of session:** ask the agent to wind down using this doc, e.g.

> Wind down this session per `Developer Documentation/Reference/Session Wind-Down.md`.

**Start of next session:**

> Continue from living docs only (ignore prior chat). Read `Developer Documentation/Project Status.md` and `Developer Documentation/Open Threads.md`, then any linked plan/spec and Backlog rows. Recommend what to do next.

---

## What to record

Capture only what the next agent needs to pick up cleanly. Prefer a few concrete lines over a transcript.

**Always useful**

- What was in flight (Backlog ID(s) if any)
- Where things stand (done / mid-flight / paused)
- The single best next action
- Links to the plan, spec, or key files if not obvious from Project Status

**Add when it matters**

- Open questions, decisions, or blockers, and work handed to a subagent that isn't finished
- Intentional pauses ("stopped here because…")
- Anything that would be wrong if the next agent only read an outdated Project Status row

Skip narrative, debate history, and "we also discussed…" unless it changes what to do next.

---

## Where to write it

1. **Project Status** — where the next session starts  
   - Refresh **Now** for work this session touched. Fill in **Where it stands** and **Next step**, so the row makes sense without this chat.  
   - Do **not** add Next or Later sections to Project Status.  
   - Set **Last verified** to today.

2. **Backlog** — update only if Status, Priority, or Notes no longer match reality.

3. **Active plan or spec** — only if phases, status, or "next" notes need to match what Project Status says.

4. **Open Threads**
   - Add anything still waiting on the product owner or a role.
   - Close what was answered, after recording the outcome in the doc that owns it.
   - Delete rows closed more than 14 days ago.

5. **Changelog** — check that this chat's shipped work is logged, along with any decision, rule, value, or term it changed in a Reference doc. Add what's missing.

Ship / pause / archive workflows stay with those docs (see the Developer Documentation README); wind-down just makes Project Status and related docs true enough to resume.

---

## Shared files

Other sessions may edit the same docs. Re-read before writing. Change only the Project Status, Backlog, and Open Threads rows this session worked on, apart from deleting old closed threads.

---

## After wind-down

Briefly confirm what you updated and the next step you left for the following session. That confirmation is for the human — the durable truth is in the docs.
