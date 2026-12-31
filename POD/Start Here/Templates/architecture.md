# Architecture

**Template version:** v.06

## How to use this doc

**Current technical truth only.** Update when the system changes.

Fill each section for this project. Use `TBD` until there is something to describe, and `None` or `Not applicable` when a section doesn't apply — don't delete sections.

**Log changes:** When a decision, rule, value, or term here changes, add a Changelog entry saying what changed, from what to what, and why. Skip typos, rewording, and filling in a `TBD`. Don't keep a history in this doc.

Not this doc: product rules (Product Rules, if used); coding style and conventions (Implementation Principles); shipped history (Changelog); this week's work (Project Status).

**Last verified:** YYYY-MM-DD  
**Against:** codebase  
**Environment:** [toolchain · runtime/device]

---

## Overview

3–5 sentences for engineers: what the system does, target platform/runtime, and the architectural style in one sentence.

---

## Tech stack

The languages, frameworks, platforms, and services this project uses. Mark a choice `Assumption:` until the product owner confirms it.

| Area | Choice | Why |
|------|--------|-----|
| | | |

---

## Layer map

Who talks to whom. For each layer: its one job, and what it is **not** allowed to do.

```
[Layer] → [Layer] → …
```

| Layer | Job | Not allowed |
|-------|-----|-------------|
| | | |

### Boundary rules

Rules new code must follow (e.g. who may write to storage, where business rules live). Give each rule a one-line *Why:* so it isn't reopened.

- 

---

## Folder structure

Real source layout today, not aspirational. **If this won't stay current, delete this section.**

```
[Project root]/
├── …
```

---

## Data flow

One representative end-to-end flow (e.g. user action → state → storage → UI). Name the mechanisms on critical paths.

1. 

---

## State management

What owns which state, and which tools to use when.

---

## Persistence

| Data | Storage | Notes |
|------|---------|-------|
| | | |

---

## Networking

`None` if offline-only.

---

## Dependency management

How dependencies are wired, and any explicit exceptions. `None` if not applicable.

---

## Concurrency

Threading / async expectations and any shared-access rules. `None` if trivial.

---

## Third-party dependencies

| Package | Why |
|---------|-----|
| | |

Also note what you deliberately **did not** add, if it matters for future work.

---

## Known constraints / non-goals

What this architecture doesn't solve yet, or doesn't plan to. Each row either cites the Backlog row that addresses it or says why it's accepted. A plan that addresses a row removes or updates it in its **Update evergreen docs** phase, and that Backlog row says so in its Notes. A new constraint gets a row here and either a Backlog row or the product owner's acceptance. If the project has Implementation Principles, rows starting "Principle not met" are its known gaps; anything else that breaks a principle is a new finding.

| Constraint | Today | Addressed by |
|---|---|---|
| | | Backlog NN, or Accepted: [reason] (product owner, date) |
