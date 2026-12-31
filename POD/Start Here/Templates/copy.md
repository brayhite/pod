# Copy

**Template version:** v.03

## How to use this doc

The words users see in the product, and what the app shows today. **This doc is the requirement for on-screen text.** The product owner edits the **Copy** columns. When a **Copy** value differs from **In code today**, Engineering changes the code or string resources to match, then updates **In code today** in the same change. A design spec proposes copy; once the product owner locks it, it lands here and the spec points here.

It is also the implementation reference. **Key** names the string resource each line comes from, so anyone can find where text lives in code, and every screen's text can be compared side by side.

- **Copy** is what the user should see. `TBD` means not decided yet.
- **In code today** is `Matches`, the text the app shows instead, or `Not built` when the screen doesn't exist yet.
- `{name}`-style placeholders are filled in by the app.
- Words follow Terminology, if used. When a term changes there, update it here too.

**Log changes:** When a decision, rule, value, or term here changes, add a Changelog entry saying what changed, from what to what, and why. Skip typos, rewording, and filling in a `TBD`. Don't keep a history in this doc. Updating **In code today** to match doesn't need an entry.

Not this doc: what a word means (Terminology, if used); how a screen looks and behaves (design specs); rules the product follows (Product Rules, if used).

**Last verified:** YYYY-MM-DD  
**Against:** [what the copy was checked against, e.g. design specs, string resources, the app]  
**Environment:** N/A

---

## Copy rules

Style every screen follows. Give a short example where it helps.

- **Capitalization:** [e.g. sentence case for buttons, title case for page titles]
- **Voice and tone:** 
- **Numbers, dates, and times:** [format, with an example]
- **Read aloud:** [how assistive tech reads text that differs from what's shown]
- **Unwritten copy:** [how placeholder text ships so it's easy to spot in testing]

## By screen

| Screen | Element | Copy | Key | In code today |
|--------|---------|------|-----|---------------|
| | | | | |

## By [feature]

Optional. Use when several features show the same pieces of copy in different words, for example one column pair per game mode or per plan tier. Screens then read each feature's value instead of hard-coding it. Put each value's key in its in-code-today cell.

| Copy | Where it shows | [Feature A] | [Feature A], in code today | [Feature B] | [Feature B], in code today |
|------|----------------|-------------|----------------------------|-------------|----------------------------|
| | | | | | |

## Open

Copy questions not decided yet.

- 
