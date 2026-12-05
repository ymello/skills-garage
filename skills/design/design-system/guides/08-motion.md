# 08 - Motion

Motion rules that travel with every direction, plus one worked example of contained motion.
The approved direction chooses contained or expressive movement. Copy that choice. If it is
silent, record one labeled proposal and a reduced-motion alternative. Do not install the
millisecond table below as the system.

The public token list read on 2026-11-08 did not include duration or easing. Record motion
in `design-system.md`. Showing the values on a documentation frame is fine. Do not claim a
native motion token, and do not claim the tool can never gain one. Paper shows static frames
unless the current session proves otherwise. An annotation is not a running animation and
is not a reduced-motion test. Re-check the session before asserting support.

## Tokens

| Token | Example | Use |
|---|---|---|
| duration-fast | 150ms | Hover, press |
| duration-normal | 200ms | Selection, local feedback |
| duration-slow | 300ms | Collapse/expand |
| duration-slower | 500ms | Content swaps |
| ease-out | decelerate | Entering, feedback |
| ease-in-out | symmetrical | State changes |
| ease-in | accelerate | Exiting |
| linear | constant | Continuous loops (spinners) |

Composite names (optional examples): `button-press`, `overlay-open`, `overlay-close`,
`loading`. An offset reuses a spacing token the spec already has. 4px is an example, not
a required distance. The model table below is the same contained example, not a catalog
every project must adopt. Size change belongs only where the direction asks for it.

## Models

| Model | Use | Motion |
|---|---|---|
| control-hover | Color/border/opacity on interaction | fast + ease-out |
| control-press | Pressed state. Size changes only if the direction says so | press composite |
| selection-change | Selected item, day, option, switch | normal + ease-in-out |
| region-enter | First appearance of a ready region | long curve, fade + 4px from below to rest |
| content-change | Explicit tab/step change | fade, max 4px, mid-long duration |
| overlay-enter/exit | Modal / sheet open and close | open slower than close; max 4px |
| collapse-change | Reveal/collapse content | slow + ease-in-out; animate to natural height |
| action-feedback | Local confirmation after a response (icon + text) | normal + ease-out fade |
| loading | Appearance of a local indicator | fast fade-in; loops keep their own cycle |

## Rules

- Motion explains change; it never decorates. If nothing changed state, nothing moves.
- **No** `transition: all`, no per-row/per-card cascades, no bounce. A size change on press
  is allowed only when the direction specifies it, and the reduced-motion path removes the
  movement. Do not both require a hover that grows and ban every size change.
- Only **ready and visible** regions enter. A data refresh is not a new entrance.
- A request never waits for an animation. Success feedback appears only after the response.
- Overlays animate out **before** unmounting (keep a snapshot of their content during exit).
- A side column of a modal moves with the modal, not as an independent panel.
- Selection state is also exposed semantically (pressed/checked), and items do not move.
- Forms keep their inputs across animation; do not remount them to restart an animation.
- Visible data is not replaced with a skeleton on a small local mutation.
- Continuous loops (spinners, pulses) keep their original cycle; do not speed them up to
  match the token durations.
- **Reduced motion:** always provide a reduced path (remove movement, keep opacity or
  instant change).

## Gotcha: fixed overlays under animated ancestors

An ancestor that keeps a `transform` after animating becomes the containing block for
`position: fixed` descendants. Popovers and overlays then open offset from the click and can
be clipped. In designs, mark floating layers as portal-rendered (attached to the page root),
not nested in an animated region.

## In Paper

Document motion as specified values, a Motion frame with the model table, and annotations
on components (model name + token). Do not treat that frame as executed motion. Follow the
Paper skill for how the file is edited; this guide does not add a second tool procedure.
