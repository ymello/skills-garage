# 11 - UX writing and product voice

Words are part of the design system. Interface copy and the way you talk to the user about
the product must use the project's own vocabulary, not internal jargon.

## Two layers

1. **Conversation and UI copy** - plain language of the product's real users and domain.
   Situation first, then the question. No acronyms, ids, file paths, or implementation
   terms.
2. **Technical package** (specs, code, tests) - may use the internal term. On first
   mention, link the two ("in the booking link (`/book/[slug]`)").

If a question only makes sense with the internal term, the question is wrong: rewrite it
around the **situation**.

## Glossary (per project)

Each project keeps a glossary in `design-system.md`, in the voice section of
[the spec template](../templates/design-system-spec.md):

| Say this (user language) | Do not say (internal) | Code term |
|---|---|---|
| e.g. "store" | "tenant" | `Tenant` |

Rules:
- Build it during Bootstrap (Round 1 of the interview) and extend it as new concepts appear.
- UI text, empty states, errors, buttons and tooltips all use the left column.
- Technical roles, ids and flags never appear in UI copy.

## Test

If the product's real user would not understand the sentence at first read, rewrite it.

```
Bad:  "Override wins over the holiday rule for staff on the public route?"
Good: "If you block Tuesday, customers stop seeing that time. You can still book someone
      from the panel. Is that right?"
```

## Asking the user questions (as Claude)

- One concrete situation per question (a Tuesday, a holiday, a Sunday morning).
- Say what the **end user** sees and what the **operator** can still do.
- Close with "is that right?", not "confirm item G4b?".
- At most 3-4 questions per message, all in this tone.
- Never number internal gray areas to the user; ids live in the technical package after the
  decision exists.

Voice follows the approved direction. Do not reopen aesthetic exploration while writing a
label. A site and a product may differ in how dense the sentence is. They share one glossary.

## UI copy rules

- Language and locale come from the spec. Do not mix languages in one screen.
- Buttons are explicit verbs ("Delete account"). No "OK". All caps only when the approved
  voice specifies that treatment.
- Titles are nouns or concrete verbs; one idea per sentence.
- Errors: what happened + what to try next. No codes, no blame.
- Empty states: situation + next step (see `10-states-and-empty-states.md`).
- Links never "click here" / bare "Learn more"; the text or accessible label says the
  destination.
- Destructive actions name the thing and the consequence.
- Use realistic content in designs, never lorem ipsum.
- Consistent terms: one word per concept across the whole product.

## Checklist

- [ ] Glossary exists in the spec and the copy follows it.
- [ ] No internal terms in UI text or in questions to the user.
- [ ] Buttons are verbs; errors are actionable; empty states have a next step.
- [ ] One language per screen; terms consistent.
