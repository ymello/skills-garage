# 10 - Screen states and empty states

Every screen that shows data or reacts to input has more than one state. A design with only
the "happy path" is incomplete. Check this guide before calling a screen done.

## State coverage per screen

For each data-driven screen, list and design:

| State | Question it answers |
|---|---|
| Populated | Normal content |
| Loading | Content is coming (skeleton or indicator, see `03-component-selection.md`) |
| Empty | Nothing to show yet or after filtering |
| Error | Something failed; what can the user do? |
| Partial / limited | Some data missing, degraded, or read-only |
| No permission | User may not see or do this (hide, disable, or explain) |
| Success / done | Result of an action (toast, receipt, confirmation) |

Also, per form field and control: default, hover, focus, pressed, disabled, loading, error,
success where relevant.

Modes, states, and responsive rules are different. A mode is light/dark or
comfortable/compact, and only when the spec needs it. A state is hover, focus, pressed,
selected, disabled, loading, error, or success for that component. Responsive rules change
layout by available space. Do not design the full cartesian product. Record the matrix the
project adopts and the cases that do not apply.

A marketing page with no data region does not need an empty table. It still needs the
states of the content and controls it actually has.

Rules:
- Design the adopted states for the viewports in scope, as sibling frames, not as separate
  routes. A data screen still needs populated, loading, empty, and error unless the spec
  says why one does not apply.
- Empty, loading and error must not shift the surrounding layout more than necessary; reserve
  space where possible.
- Record the state matrix (screen x state x viewport) in the Paper file and in the spec's
  component/screen notes.

### Naming frames in Paper

Use a consistent path so states are findable:

`Area / Screen / Variant / State / Viewport`
Example: `Reports / List / Empty / Desktop`, `Reports / List / Loading / Mobile`.

## Empty state types

Different causes need different messages and actions. Pick the type first.

| Type | Cause | What to offer |
|---|---|---|
| First use | Nothing created yet | Explain the value and give the **primary action** to create the first item |
| No results | A search or filter returned nothing | Say what was searched, offer to clear/adjust filters |
| Cleared | User finished or removed everything | Brief confirmation; optional next action |
| Error-empty | Data could not load | Say what failed; offer retry (this is an error state, not a plain empty) |
| No access | User lacks permission | Say why and who can grant it; no dead-end |
| Not built yet | Feature coming soon | Honest "coming soon"; do not fake content |

## Anatomy

Required: **illustration or icon + title + short text**. Add one action when the user can
do something. Optional second action (secondary/tertiary). Rules:

- One empty state per region (never stacked). Alignment comes from the spec. Centered in
  an empty page region is an example, not the rule. Inside a table or list, keep the
  structure and place the message in the body.
- Title says what is empty ("No clients yet"); text says why and what to do next.
- Do not duplicate the page heading in the title.
- Primary action matches the first-use intent ("Add client"). No primary action when the
  user cannot act (no-access, cleared).
- Decorative illustration has empty alt; the message must stand without the image.
- Inside tables and lists: keep column headers, show the empty state in the body; inside
  small cards use a compact version (icon + one line).
- Never leave a blank area, a bare "No data", or a spinner that never resolves.

## Copy pattern

- Say the situation in plain words, in the user's language: "No clients registered yet."
  not "Empty dataset".
- Next step as a verb: "Add your first client".
- Search/filter: echo the query or filter when it helps: "No bookings match 'Tuesday'."
- Errors: what happened + what to try. No error codes or blame.
- Keep a project glossary (see `11-ux-writing.md`) so empty-state copy matches the rest.

## Loading and error pairing

- Loading shows structure (skeleton) for content, an indicator for indeterminate waits.
  When data arrives, the skeleton disappears; never leave it on screen.
- Error offers a retry and keeps already-loaded content when possible.
- Do not flash a loading state for very fast operations; do not animate a refresh as a first
  entrance (see `08-motion.md`).

A frame with a drawn focus ring supports visual review only. It does not show keyboard
focus, assistive technology, or a running animation.

## Previewing states

States that are hard to reach (empty, error, slow loading) should be easy to reproduce for
review: fixtures, preview flags in development only, or dedicated Storybook-style stories.
In the spec, note how each hard-to-reach state is triggered, and that preview mechanisms
must be disabled in production.

## Checklist

- [ ] Every data screen has the adopted states for the viewports in scope. Do not add a
      desktop and a mobile frame the spec did not ask for.
- [ ] Empty type chosen (first use / no results / cleared / error / no access / not built).
- [ ] Illustration/icon, title, text, and an action when the user can act.
- [ ] Layout reserves space; nothing jumps when state changes.
- [ ] Copy follows the project glossary and tone.
- [ ] Frames named with the path convention.
