# Implementation Principles

**Template version:** v.04

## How to use this doc

Default rules for day-to-day work and for new implementation plans. A plan may record an exception under **Exceptions to principles**; it should not re-argue these. Give each rule a one-line *Why:* so it isn't reopened.

These rules apply to all code. Older code that doesn't meet a rule yet is a known gap only if it's listed in Architecture → Known constraints, in a row starting **Principle not met** (without an Architecture doc, list it under the rule itself). Anything else that breaks a rule is a new finding, so report it. A change that touches code with a known gap either closes the gap or records it under its plan's **Exceptions to principles**.

**Log changes:** When a decision, rule, value, or term here changes, add a Changelog entry saying what changed, from what to what, and why. Skip typos, rewording, and filling in a `TBD`. Don't keep a history in this doc.

Not this doc: rules the product follows for its users (Product Rules, if used); how the system is laid out today (Architecture); shipped history (Changelog).

**Last verified:** YYYY-MM-DD  
**Against:** codebase + principles  
**Environment:** [toolchain] or N/A

---

## Invariants

Technical rules the code must always enforce. For rules about what users experience, point at Product Rules (if used) instead of restating them here or in every plan.

- 

## Data

Storage defaults, safe decoding, and shared-access rules. Leave layer boundaries to Architecture.

- 

## Conventions

- Naming (types, files, modules):
- File organization:
- Unsafe shortcuts (e.g. force unwraps, `any`, ignored errors) — policy:
- Product words in code, comments, and on-screen text: follow Terminology and Copy, if used.

## Error handling

- When to fail softly / keep the last good state:
- When to throw or handle explicitly:
- How unexpected failures surface to users:

## UI and interaction

How UI is built: tap targets, motion and reduced-motion handling, text sizing, accessibility labels, feedback. What users can rely on belongs in Product Rules (if used).

- 

## Plans and code

Framework and concurrency preferences, file size, state ownership (one line — details in Architecture), and how to write plans.

- 

## Testing

What to test automatically and manually by default. Point to QA and Testing for inventory.

- 
