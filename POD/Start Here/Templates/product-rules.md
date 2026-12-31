# Product Rules

**Template version:** v.02

## How to use this doc

Rules the product always follows, from the user's point of view, whatever the feature or screen. Specs, plans, code, and reviews follow these and point here instead of restating them.

Write each rule as behavior a user would notice: what always happens, or never happens. Give it a one-line *Why:* so it isn't reopened. Leave out sizes, timings, and on-screen text; those live in the design specs and Copy. Rules for a single feature live in that feature's own doc (for a game, its game modes doc); this doc holds the rules that cross features.

Add or change a rule only with the product owner's approval. Use `TBD` rather than guessing.

**Log changes:** When a decision, rule, value, or term here changes, add a Changelog entry saying what changed, from what to what, and why. Skip typos, rewording, and filling in a `TBD`. Don't keep a history in this doc.

Not this doc: what the project is and who it's for (Project Overview); how the code enforces a rule (Architecture / Implementation Principles, if used); words and on-screen text (Terminology / Copy, if used); open work (Backlog).

**Last verified:** YYYY-MM-DD  
**Against:** [what the rules were checked against, e.g. the app on a device, design specs]  
**Environment:** N/A

---

Suggested sections. Delete any that don't apply, and add others the product needs.

## Platform and appearance

Devices, orientation, light and dark appearance, and text size.

- [Rule] *Why:* [reason]

## Data and privacy

What is kept, where, what leaves the device, and what the user can delete.

- 

## Accounts and sync

- 

## Leaving and returning

Launch, interruptions, backgrounding, and what the user finds when they come back.

- 

## Destructive and irreversible actions

What asks before it acts, and what can be undone.

- 

## Errors and empty states

What the user sees when something fails, or when there is nothing to show yet.

- 

## Accessibility

What every user can rely on, on every screen. How it's built (tap targets, motion settings, text sizing) goes in Implementation Principles.

- 

## Patterns across screens

Behavior that must work the same way everywhere, such as how a sheet is dismissed or how a choice is confirmed.

- 
