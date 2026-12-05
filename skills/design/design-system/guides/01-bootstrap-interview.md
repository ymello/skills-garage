# 01 - Bootstrap interview

Goal: fill [the spec template](../templates/design-system-spec.md) into `design-system.md` at the project root,
with the fewest questions that remove guessing. One main spec file is enough. Add an annex
only when volume justifies it.

## Rules for the interview

- Ask **objective questions** with 2-4 options and a recommended default. Batch up to 4
  related questions per round. Skip a question the materials already answer.
- Inspect first, ask second. Read the codebase, existing Paper file, brand assets, README,
  brand specs (for example `brand/design/`) when they are in reach, and any screenshots
  before asking what you could have found.
- State a technical invariant from `02-foundations.md` without asking: roles, contrast,
  named scales, composed type, one grid, max content width. Do not treat the worked
  examples in that guide (8pt, white, soft radii, two weights, 12 columns, four shadows,
  hover that grows) as already settled, and do not ask a question per number.
- A recommended default in this interview is for a non-visual fact (platform, locale),
  not for radius, ground, or type. Do not offer the foundations example as the look.
- Do not pick hex or fonts while visual direction is still an open choice.
- A shared brand foundation does not require the same density or composition on a site and
  in a product. Record the reason for each difference. Do not force both contexts into
  every project.

## Round 1 - Context (cover; ask only the gaps)

1. Product type and audience (consumer app, dashboard, marketing site, internal tool), and
   which contexts are in scope.
2. Platforms: web, mobile web, native iOS/Android. Platform changes targets and overlay
   behavior. It does not by itself decide that every Select is a bottom sheet or that
   every small screen paginates by infinite scroll.
3. Brand: existing logo, colors, fonts, and decisions to respect, or still open?
4. Language/locale and how the product's real users talk (start the glossary: 3-6 terms
   where the internal word differs from the user's word).

If a fifth question is needed, hold it for a second batch in the same round.

## Round 2 - Visual direction

Skip when an approved direction, or brand constraints that already define the visual
system, exist. Map those rules into the spec. Ask only what still blocks a faithful spec.
Do not reopen mood exploration.

When the brand has assets (for example a logo) but no digital pattern, stop and use the
`aesthetic-direction` skill before choosing palette, type, or a mood word. Do not assume a
reference-brand palette, another system's palette, or any of the four starter families as the
default look.

If that skill is in progress, this interview waits for a human choice. It does not turn a
recommendation into approved tokens.

Themes (light only, or light plus dark) and density (comfortable or compact) are spec
contracts, not a promise of a native theme switch. Corners, ground, type contrast, column
count, elevation, and hover emphasis come from the approved direction. The foundations
examples do not fill them.

## Round 3 - Scope

1. Which components are needed now? Start from the shared nucleus when the system needs a
   UI: text styles, icons, button, icon button, link, field with label/helper/error,
   surface, divider. Add families only for the current task: selection, feedback,
   navigation, overlays, data display. A site with no form does not need an input on the
   finished page. A panel task may need a table, selection, and batch actions.
2. Any components that must NOT exist, or patterns the project refuses?
3. Icon set: an existing library, or an open choice to record?

Read [apps e painéis](contexts/apps-and-dashboards.md) or
[sites e landing pages](contexts/sites-and-landing-pages.md) for the context in scope.
They add decisions; they do not replace the shared rules.

## Output checklist

Before asking the user to approve the spec, verify:

- [ ] Every color has a role and a contrast-checked pairing (>= 4.5:1 text, >= 3:1 UI).
- [ ] Divider and control border are separate roles; control border is >= 3:1.
- [ ] Brand color tested as text on surface; if it fails, marked "fill only" with an
  `on-brand` pair.
- [ ] Feedback colors (success/error/warning/info) are distinct from brand colors.
- [ ] Scales the system actually uses are named. Foundations examples were not copied in silence.
- [ ] Grid in scope has margin, gutter, and max content width. Column count matches the direction.
- [ ] Component list matches the current task, not a prebuilt full catalog.
- [ ] Chosen direction, token levels, and validation status have a place in the spec.
- [ ] Site and product differences, if both are in scope, cite the same foundation.
- [ ] Unresolved items are in the spec's pending section, not guessed.

Show the spec summary (not the whole file) and ask for approval. Only after approval go to
Paper.
