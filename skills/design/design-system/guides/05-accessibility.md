# 05 - Accessibility (design)

Based on WCAG 2.2 plus Deque/Nielsen heuristics. These rules apply to every design.
Full conformance still needs manual testing with assistive technology (VoiceOver, TalkBack,
NVDA/Narrator) and a specialist review.

## Contrast

- Text >= 4.5:1. Large text (>= 18pt, or 14pt bold), icons and UI component boundaries >= 3:1.
- Record approved text/background pairs in the spec; validate any new pair before use.
- Never use alpha colors as main text. Be extra careful with text under 16px.
- Never convey meaning by color alone; add icon/label/text.

## Focus

Separate the criterion from the drawing recommendation.

- **Focus Visible**, WCAG 2.4.7 (AA): the keyboard focus indicator is visible.
- **Focus Not Obscured (Minimum)**, WCAG 2.4.11 (AA): a component that receives keyboard
  focus is not entirely hidden by author-created content. This criterion is not about the
  indicator's thickness or color. It is not Focus Appearance.
- **Focus Appearance**, WCAG 2.4.13 (AAA): area and contrast of the indicator. The 2px
  outer stroke with a 2px gap, in the system's focus color, is a design recommendation in
  this guide. It is not the definition of 2.4.11 and it is not an automatic AA pass.
- Do not remove or restyle focus per component. Entering or leaving focus must not move or
  flicker the layout.
- Overlays: specify that focus moves into the layer, stays inside, and returns to the
  trigger. Specifying that behavior does not mean the design tool runs a focus trap.
- Decorative icons are not focusable; meaningful ones are focusable and labelled.
- A screenshot of a drawn focus ring is a visual review. It does not show that keyboard
  focus, focus order, or assistive technology works.

Normative references: [2.4.7](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html),
[2.4.11](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html),
[2.4.13](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance.html).

## Accessible names, roles, states

- Every interactive element has a name. Icon-only buttons and generic links ("Learn more")
  get a descriptive label that completes the destination/action.
- Use the specific role (button, link, checkbox, radio, switch, tab, progressbar, search,
  menuitem, list/listitem). Expose state (expanded, checked, selected, disabled, busy).
- Mechanism is per platform. Web: semantic DOM + ARIA. Native mobile: platform
  accessibility role/label/state APIs. Do not mix them. In design, annotate the intent
  (role, label, state) so the implementer picks the right mechanism.

## Images and illustration

- Decorative: empty alt. Meaningful: short description of content.
- Essential information never lives only in an image or only in alt text. A caption does
  not replace alt.

## Text and zoom

- Text scales to 200% without loss of content or function (WCAG 1.4.4, AA).
- **Reflow**, WCAG 1.4.10 (AA): at a width equivalent to 320 CSS pixels, content can be
  used without scrolling in two dimensions. Parts that need a two-dimensional layout for
  meaning or use can be excepted: data tables, maps, diagrams, video, games. The exception
  is for that part, not a license for the whole page to scroll horizontally. A table may
  scroll in two directions; ordinary prose should not.
  See [Understanding 1.4.10](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html).
- Text spacing the layout must tolerate (WCAG 1.4.12, AA): line height to 1.5× the font
  size, paragraph spacing to 2×, letter spacing to 0.12×, word spacing to 0.16×. These are
  overrides the content must survive, not the brand's default type style.
- No essential text baked into images. Set the content language.
- Do not lock font sizes.

## Motion and time

- Respect reduced-motion preferences: reduce or remove non-essential animation (see
  `08-motion.md`). No dangerous flashing.
- Loading announced politely ("Loading content...") via status/live region.
- No time limits without a way to extend or disable.

## Touch targets (mobile)

- Design recommendation in this guide: a **44x44pt** hit area. If the visual is smaller,
  enlarge the hit area without changing the visual. 44 by 44 CSS pixels is the stricter
  WCAG 2.5.5 Target Size (Enhanced), AAA, and matches common platform guidance.
- WCAG 2.2 AA is 2.5.8 Target Size (Minimum): 24 by 24 CSS pixels, with exceptions
  (inline text, user-agent control, essential, or an equivalent larger target). Do not call
  a 44pt target an AA certificate. Record which bar the project adopts.
  See [Understanding 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html).
- Do not require a complex gesture as the only way to act; provide an alternative.
- Group elements that belong together into one screen-reader stop (e.g. "Loading, 60%").

## Heuristics to keep in mind

Interaction modalities, navigation and signposting, structure and semantics, error
prevention and states, contrast and legibility, language, predictability and consistency,
timing and preservation, moving or blinking elements, visual and auditory alternatives.

## What a screenshot does not prove

A screenshot can show composition, clipping, contrast of painted pixels, and states that
were drawn (including a painted focus ring). It does not demonstrate keyboard navigation,
real focus behavior, assistive technology, running animation, reduced motion, or form
submission. Specify those behaviors now and test them later in a functional environment.
Do not mark them verified from a design-tool capture.

## Verifying after implementation

Design review catches most issues, but automated checks catch regressions. If the project
has an accessibility testing skill (for example one based on Playwright + axe-core), use it
for WCAG 2.2 AA scans, keyboard/focus tests and accessible-name checks once screens are
built. Do not reimplement those checks here.
