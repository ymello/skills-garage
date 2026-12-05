# 02 - Foundations

Principles for tokens. The project's `design-system.md` and the approved direction win.
This guide separates technical invariants from worked examples. An example is not applied
in silence, and it is not a question to ask one by one.

Priority when things go wrong: **color -> spacing -> radius**. Most mistakes happen there.
That is a review order, not a look.

## Token layers

Use three layers. The names in the spec template are illustrations, not a required API and
not a statement of native Paper support.

- **Primitive:** available values (a palette step, a space step, a size, a weight, a
  radius). Scale names are fine here.
- **Semantic:** the role in the interface (text, surface, action, feedback, focus). The
  name says the role, not the raw value.
- **Component:** only when one part must vary without changing the semantic role. Point it
  at the semantic token when possible. Do not build a full alias layer without a need.

A token field records name, level, type or unit, role, value or reference, source, applicable
modes or contexts, constraints, and decision status. Color fields include the allowed pair
and the computed contrast. Font fields include known availability and license dependencies.
Motion fields include purpose and a reduced-motion alternative. Unknown stays open.

Public Paper token docs read on 2026-11-08 enumerate Color, Radius, Spacing, Container,
Breakpoint, Font family, Font weight, Font size, Line height, and Letter spacing, as CSS
variables inside one file. Composite style classes and multiple modes (dark, compact) were
on that page's roadmap. Opacity, shadow, border width, and motion were not in the list:
keep them in the spec. Do not claim native token support, and do not claim the tool can
never represent them. Copying tokens to another file does not keep them in sync. Re-read
the session's Paper instructions before creating tokens. The procedure is the
[Paper workflow](../../paper/references/workflow.md).

## Invariants

State these. Do not ask them again, and do not replace them with a direction.

- Semantic color is by **role**, not by hue. Brand color is identity. Button hierarchy is
  by emphasis type, not by a second hue (see `04-composition-rules.md`).
- **Feedback** (success, error, warning, info) keeps one meaning. Do not reuse success for
  an error.
- **Divider** and **border-control** are different roles. Divider may be light. Control
  boundaries (input, checkbox, radio) reach >= 3:1 against the surface (WCAG 1.4.11).
- **On-brand** text or icon on a brand fill reaches >= 4.5:1. If the brand color fails as
  text on the surface, mark it fill-only and define the on-brand pair. A light or saturated
  brand (yellow, lime, cyan) often fails; chrome yellow on white is about 1.6:1. Compute
  the ratio. Do not eyeball it.
- Contrast reference: text >= 4.5:1; large text, icons, and UI boundaries >= 3:1. Meaning
  never by color alone. **Never alpha as primary text.**
- Values the system uses sit on a **discrete named scale**. Do not mix an off-scale value
  inside one block. The steps and the names are the spec's.
- Text styles are **composed** (size, weight, line height, tracking together). Do not loosen
  size or weight to fake another role. Button styles stay on buttons. Overline styles do
  not become body.
- One grid. Margin and gutter may change by breakpoint. Above the widest breakpoint, cap
  the content width and let the side margins grow. Do not stretch the reading measure.
  Column count is not fixed in this guide.
- Elevation, shadow, and opacity, when the direction uses them, use the project's scale.
  An ad-hoc shadow is not a scale. The public token list above did not include them.
- One icon set. Decorative icons have no name. Informative or interactive icons have an
  accessible name. Icon color comes from a token. Essential information is not only in an
  image.

## From the approved direction

Radius, ground, weight and type contrast, density, column count, elevation, hover emphasis,
icon size, and motion come from the approved direction. Copy them into the spec.

If a choice would change the look and the direction does not cover it, send that axis back
to the direction record in one note. Do not open a new interview, and do not fill it from
the example below.

If the direction is approved and silent on a detail that does not change the look, write
one labeled proposal in the spec and continue.

Do not assume light mode, pure white, soft corners, two weights, 12 columns, four shadows,
or a hover that grows.

## Worked example

The numbers in this section are one neutral illustration. They are not a default, not another
brand's system, and not applied when the project has no opinion.

### Color ramp

An intent can use a short named ramp. One example is five steps: `lightest, light, medium,
dark, darkest`, with `medium` as the base, darker steps for text or pressed, lighter steps
for soft fills. A 10-step tint ramp and alpha steps (8/16/24/32/64/80%) are optional
examples for charts, scrims, and state, not for primary text. Error in a field still needs
tone plus icon plus message, not only a red border.

### Spacing

Name every step the spec uses. An 8pt base, with a 4px sub-step for icon and text, is one
example: `4, 8, 16, 24, 32, 40, 48, 56, 64, 80`. A 4pt base or another module is valid when
the direction is denser or more open. Example type names (`stack`, `inline`, `inset`,
`squish`) describe jobs, not required token ids.

### Radius and border

The direction chooses angular or soft. A soft example is `0 / 4 / 8 / 16 / pill / circle`.
An angular example is `0` plus at most one small radius. Do not round cards to 8 or 16, and
do not pill chips, unless the direction says so. Do not put a pill radius on a large surface
or a circle radius on a rectangle: those are geometry mistakes, not a style. Within one
group, use the radius the spec named for that group. Border widths, when used, are a named
scale. `1 / 2 / 4` is an example.

### Typography

How many weights, and how strong the contrast between display and label, comes from the
direction. Two weights are an example of a restrained system, not a cap. Roles still exist:
heading, subtitle, body, link, caption, overline, button label. Line height and letter
spacing are token types in the Paper list above; px for line height and em for tracking are
one workable pair of units, not a required format. Text at or below 12px is a contrast and
zoom risk. Use it only where the direction's dense UI still meets the accessibility guide.

Check the font is available before using it. Record known license or fallback dependencies.
Do not invent them. Body text should survive 200% zoom (see accessibility).

### Grid

Record columns, margin, gutter, and max content width per breakpoint in scope. Twelve
columns is a common example, not the required grid. On that example, a small screen often
shows fewer columns; "4 visible" is not a rule. Never lock one margin for every breakpoint.
No second grid, and no content outside the grid the spec defined.

### Elevation, opacity, icons

Zero elevation is valid. Four levels with a low-opacity black shadow (about 8%) is an
example of a soft stack, not the starting point. Hover that raises one level and grows a
few pixels is an example of emphasis, not the required interaction. The direction decides
whether hover changes color, elevation, size, or nothing.

Opacity steps such as `0.8 / 0.64 / 0.32 / 0.16 / 0.08` are an example for disabled or scrim,
not for text hierarchy.

Icon sizes come from the direction and the components. `16 / 24 / 32 / 48` is an example
ladder, not a required set.

## Mood and palette method

If visual direction is still open, do not invent it here. The `aesthetic-direction` skill
compares directions and waits for a human choice. This section only helps once that choice,
or an existing brand system, is known.

1. Start from the approved direction or the brand's existing decisions, not from a default family.
2. Every color traces to that decision. Do not import another system's or a reference case's palette.
3. One intense color moment is an example of restraint, not a cap, when the direction needs more roles.
4. Generic palettes are a risk, not a ban: warm off-white with terracotta, navy with electric
   accent, or white with earth tones can be right when the brand evidence says so. They are
   not a house style to apply when evidence is missing.
