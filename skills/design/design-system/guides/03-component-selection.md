# 03 - Component selection

Decision guides for components that are easy to confuse. Component names vary per project;
map them to what exists in `design-system.md`. If the system lacks one of the options, say
so instead of substituting a lookalike.

Build a component only when the current task needs it. A button and an input can appear in
a direction comparison without becoming mandatory on a finished page that has no form.
Context-specific choices live in [apps e painéis](contexts/apps-and-dashboards.md) and
[sites e landing pages](contexts/sites-and-landing-pages.md). Patterns from one product
are not universal rules.

## Tags (read-only / toggleable / removable)

Choose by **interaction**:
- **Read-only**: label or category, no click.
- **Toggleable**: click toggles on/off (filters, categories). Shows a check when selected.
- **Removable**: has an "x" that removes it.

Never swap one for another. No "x" on things that should not be removed. When many tags
appear, keep their emphasis below the primary action unless the spec says otherwise.

## Tag vs Badge

- **Badge**: passive, **never clickable**, attached to another element. Counts, status,
  short highlight ("New"). Often floating over/near the element (number on a bell).
- **Tag**: label, category or filter of a piece of content. May be interactive.

Badge to categorize/filter -> wrong, use Tag. Tag as notification counter -> wrong, use
Badge.

## Overlays: Dialog vs Modal vs Bottom Sheet

| Need | Component |
|---|---|
| Critical decision that blocks the flow (confirm, destructive) | **Dialog** |
| Specific interaction needing immediate focus, flexible content | **Modal** |
| Supplementary actions/content anchored to bottom (mostly mobile) | **Bottom sheet** |

- Dialog is not a form and not passive info. Footer with 1-2 explicit buttons.
- Modal always has a close button. Never remove it to force a decision.
- **One layer at a time** (see `04-composition-rules.md`).

## Alert vs Toast vs Modal

- **Alert**: persistent info at the top of a page/section, present **from page load**, with
  its space reserved in the layout.
- **Toast**: transient feedback **in response to an action**. Overlays, auto-dismisses,
  shifts nothing.
- **Modal/Dialog**: only when the user must act or focus.

Never insert an Alert after a user interaction (pushes layout, causes CLS). Use Toast.
Never stack alerts. Never use a Modal for a simple notice.

## Loading vs Skeleton vs Progress

| Situation | Component |
|---|---|
| Indeterminate wait, short (heuristic: under about 3s) | **Loading / spinner**, with optional label |
| Structured content arriving (initial load **or** partial reload: filter, pagination) | **Skeleton** shaped like the content |
| Finite process with measurable progress (heuristic: longer than about 4s) | **Progress** |

Skeleton must disappear when real content arrives and must not mimic static elements. One
indicator per request. The times above choose a component. They are not timers to build.

## Pagination vs Stepper

- **Pagination**: move between pages of a data set. Numbered pages, "load more", and
  infinite scroll are options. Pick from the task and the spec. Do not treat infinite
  scroll on small screens as the rule for every product.
- **Stepper**: progress through a linear process with a start and end (usually up to 6
  steps, one at a time, allow going back).

Never swap them.

## Checkbox vs Radio vs Switch vs Select

| Need | Component |
|---|---|
| Multiple selections | **Checkbox** (group; parent reflects children) |
| Exactly one of a few options | **Radio** |
| Binary state with **immediate** effect | **Switch** |
| One of many options (> 3) | **Select** |

- Radio for multiple choice: wrong. Checkbox for immediate action: wrong.
- Switch for destructive/irreversible actions: wrong (use a button + confirmation).
- Select with <= 3 options: use Radio instead, unless the spec records a different control.
- The list pattern (dropdown, sheet, native picker, or full screen) comes from the
  project's platform and spec. A bottom sheet is one option, not the mobile default. If
  that pattern is itself an overlay, do not stack it on another overlay.

## Textfield vs Textarea vs Search

- **Textfield**: single line.
- **Textarea**: multiple lines; never for sensitive data (passwords, banking). Always a label.
- **Search**: finding content. Full screen, inline, or dropdown comes from the spec.
  A full-screen active state on a small viewport is one option, not the rule.

## Navigation: Tabs vs TabBar vs Breadcrumb vs Menu

- **Tabs**: group content into panels in a bounded area (2-10 tabs, one active). Not for
  comparing items, not for actions.
- **Tab bar** (mobile): top-level navigation, icon + short label (<= 2 words). Hide with
  the keyboard open.
- **Breadcrumb**: hierarchical path to the current page. Not on home pages; collapse long
  paths on mobile.
- **Item list vs menu**: lists present items; they are not navigation menus.

## Link vs Button

- **Link**: navigates somewhere. An inline link needs a cue besides color. Underline is
  the usual cue. Another cue is valid when the spec defines it.
- **Button**: triggers an action. Hierarchy is by emphasis, not by an extra hue. Fill,
  outline, or text are treatments from the direction, not a required costume.

## Carousel vs Slideshow

Carousel and slideshow are optional patterns, not required components. If the project
browses related items horizontally, the spec decides the width. Full-viewport and
full-width slides are two options.

## Accordion

Use for content that can stay hidden. At most one sub-level. Not for content most people
need on arrival: keep that open, or do not use an accordion. "Starts closed" is a common
default for optional disclosure, not a universal. Record the choice in the spec.

## Tooltip

Brief, read-only text on hover/focus/touch. No interactive content or images.

## Empty state

Page, list, or table with no data. Follow `10-states-and-empty-states.md`: icon or
illustration as the spec defines, plus title and text. Do not require an illustration,
and do not force the message to be centered.

## Quick reference

| If you think... | Check |
|---|---|
| "a tag" | interaction needed? three kinds |
| "a label with a number" | badge |
| "popup" | dialog / modal / sheet / toast |
| "message to the user" | alert (static, at load) vs toast (after action) |
| "something is loading" | loading / skeleton / progress |
| "choose from options" | checkbox / radio / switch / select |
