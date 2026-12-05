# 06 - Anti-patterns checklist

Use as a final review. Each item: what never to do, and the fix. No exceptions unless the
project's spec records one with a reason.

## Tokens

- [ ] **Invented token** or a token from a future/unreleased convention. Use only tokens
  that exist in the spec/Paper file; otherwise raise it as an open question.
- [ ] **Raw values** (hex, px, %, loose font weight) where a token exists.
- [ ] **Raw shadows, radii or borders** instead of the scale.
- [ ] **Loose text size/weight** instead of a composed text style; button styles used
  outside buttons; overline styles used as body.

## Color

- [ ] Meaning by color alone (error = only a red border).
- [ ] Feedback family used outside its meaning (success green on an error).
- [ ] Alpha color as main text.
- [ ] A light divider color used as the outline of an input, checkbox or radio (needs the
  >= 3:1 control border).
- [ ] A fill-only brand color (e.g. yellow) used as text or link color on a light surface.
- [ ] Light text on a mid-tone fill without a contrast check.

## Buttons

- [ ] Two primaries together.
- [ ] Hierarchy created by color instead of emphasis (primary/secondary/tertiary).
- [ ] Custom button height instead of defined sizes; mixed sizes in a group.
- [ ] Vague labels ("OK"). All caps when the approved voice did not ask for them.

## Layers and feedback

- [ ] Modal over modal, sheet over sheet, or any overlay over another overlay.
- [ ] Select stacked on another overlay when the project's Select list is itself a layer.
      Do not assume every small-screen Select is a bottom sheet.
- [ ] Modal without a close button; no exit from an overlay.
- [ ] Alert that appears after a user interaction (layout shift/CLS) instead of a Toast.
- [ ] Stacked alerts.
- [ ] Skeleton left on screen after content arrives; several indicators for one request.
- [ ] Layout that shifts when validation text appears (no reserved helper space).

## Components

- [ ] Similar components swapped (Tag/Badge, Modal/Dialog/Sheet, Tabs/TabBar,
  Pagination/Stepper, Checkbox/Radio/Switch).
- [ ] Clickable Badge.
- [ ] Switch for destructive or irreversible action.
- [ ] Select for <= 3 options; Radio for multiple choice.
- [ ] Internal/engine components used standalone.
- [ ] Rebuilding by hand something the system already provides.

## Accessibility

- [ ] Icon-only button or generic link without an accessible name.
- [ ] Focus removed, recolored, or shifting the layout.
- [ ] Touch target below the bar recorded in the spec. 44×44pt is a stricter recommendation,
      not an automatic failure line (see `05-accessibility.md`).
- [ ] Gesture as the only way to perform an action.
- [ ] Decorative image with descriptive alt, or essential info only in alt.
- [ ] Text embedded in an image.

## States and copy

- [ ] Data screen missing a state the spec adopted (populated, loading, empty, error), or a
      marketing page given an empty table it does not have.
- [ ] Blank area, bare "No data", or a spinner that never resolves instead of an empty state.
- [ ] Empty state without a next step when the user can act; stacked empty states.
- [ ] Internal jargon, ids or technical roles in UI text.
- [ ] "OK" / "Click here"; all-caps button labels unless the approved voice specifies that treatment; errors with codes and no next step.

## Layout

- [ ] Content outside the grid; stretching content beyond max width on ultra-wide screens.
- [ ] Margin/gutter locked to one value across breakpoints.
- [ ] Mixed off-scale spacing inside one block.
- [ ] Repeated rows without fixed-width slots (columns drift).
- [ ] Hover or focus emphasis that ignores the spec, including a raise-and-grow effect the
      direction did not choose.

## Motion

- [ ] `transition: all`, cascading per-row animations, or bounce. Size change on press when
      the direction did not ask for it, or with no reduced-motion path.
- [ ] Network request waiting for an animation to finish.
- [ ] Data refresh animated as a fresh entrance.
- [ ] No reduced-motion path.

## Process

- [ ] Designing without reading `design-system.md` and the file's tokens first.
- [ ] Inferring sizes/colors from a screenshot instead of exact values.
- [ ] Starting over instead of targeted fixes when a frame overflows.
- [ ] Skipping the Paper skill's review and close, or calling a tool name from an old guide
      that the current session does not expose. The procedure is the
      [Paper workflow](../../paper/references/workflow.md). Do not keep a second copy of the steps here.
- [ ] Treating a drawn state, a duplicated group, or a specified dark/compact mode as a
      native linked component or a native theme switch.
- [ ] Copying another system's values, or a reference brand's skin, into another project.
- [ ] Putting an input, table, avatar, or modal on a page only because the shared nucleus
      or the direction comparison included them.
