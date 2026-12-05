# 04 - Composition rules

Rules that cannot be inferred from looking at a component library. Where the project's
spec disagrees, the spec wins.

## Single layer rule (Modal, Dialog, Bottom Sheet)

- Show **one overlay layer at a time**. Never open a modal over a modal, a sheet over a
  sheet, or one type over another.
- If the flow needs another step or more options, **swap the content of the open layer**
  (advance a step inside it).
- Always offer an exit (close or cancel). Modal always has a close button.
- Specify that focus moves into the layer on open, stays inside, and returns to the trigger
  on close. That is required behavior for implementation. It does not mean the design tool
  executes a focus trap.
- Size and alignment come from the spec. A centered layer that stays inside the viewport,
  and a bottom-anchored layer that uses the available width, are examples. Label them as
  proposals when the spec is silent. A drag handle is not required. About 90% height and
  288px min-width are examples, not a silhouette.

**Select inside an overlay:** stack a Select on another overlay only when that Select's
list is itself a layer (a sheet, for example). A dropdown or native control that is not a
second layer does not trip this rule. Do not assume every small-screen Select opens a
bottom sheet. When the project's pattern is a sheet, do the selection in its own step or
screen instead of nesting layers.

## Buttons

- Hierarchy is **by emphasis, not by an extra hue**. Fill, outline, text, or another
  treatment comes from the direction. One primary per group. Never two primaries together.
- Do not mix sizes between primary and secondary in the same group.
- Use the sizes named in the spec. Do not invent a height. Large, medium, and small are
  example names, not a required set.
- Labels are explicit verbs ("Delete account", not "OK"). All caps only when the approved
  voice says so.
- Destructive confirmation: primary button in the danger style.
- Icon-only buttons need an accessible name.

## Feedback timing

- Persistent info -> Alert, present at load with reserved space.
- Reaction to an action -> Toast.
- Never add layout-shifting elements after load or after an interaction.
- One loading indicator per request; skeleton for structured content.

## Forms

- Every field has a visible label. Placeholder is never the label.
- Required/validation feedback uses helper text with reserved space (no layout jump when an
  error appears). Errors: color + icon + message.
- Group related checkboxes/radios. Use Radio for one-of-few, Select for many.
- Masked inputs (phone, ID, currency) show the mask pattern as helper or placeholder text.
- Character counter warns near the limit.
- Do not use Switch for something that needs a Save button.

## Lists and tables

- Repeated items align. Full width, dividers, or space between items comes from the spec.
  Don't use a chevron when the main control is a checkbox, radio, or switch.
- Tables: build columns as one block; no extra spacing that breaks alignment. Text and
  numbers align the way the spec sets for comparison (often text at the start, numbers at
  the end).
- Paper-specific: repeated rows need fixed-width slots for icons/actions so columns align
  (see the [Paper workflow](../../paper/references/workflow.md)).

## Navigation and structure

- Tabs: 2-10, one active at a time, titles as nouns or concrete verbs.
- Tab bar: icon + label, never icons only or labels only.
- Stepper: one step at a time, 1-2 word labels, allow going back.
- Pagination placement and the small-screen pattern (numbered pages, load more, or infinite
  scroll) come from the spec. Infinite scroll is not the default for every product.
- Breadcrumb: first level is home; not on home pages.

## Emphasis and states

- Hover and focus emphasis is what the spec defines: color, border, elevation, size, or
  none. Do not add a raise-and-grow effect the direction did not choose. The drawn focus
  state is not proof of keyboard behavior.
- Disabled content stays distinguishable, not by color alone. An opacity step is one
  example, not a required token. Inactive text is exempt from the contrast minimum.
- Focus ring is a fixed token: do not restyle per component.
- Entering/leaving focus must not shift layout.

## Components with restricted use

If the spec lists components as internal/engine (e.g. a snackbar that powers tooltips, a
status dot that lives inside the avatar), use them only in that parent. Do not design with
them standalone.

## Text and content

- Link text must be meaningful out of context; "Learn more" needs a descriptive accessible
  label.
- Usually at most two links in a text block. The spec may set another limit. Avoid links
  in headings unless the spec wants them.
- Wrapping titles truncate only at a line count the spec defines. Two lines, or one line
  in a tight space, are examples, not the rule.
- Realistic placeholder content, never lorem ipsum in presented designs.
