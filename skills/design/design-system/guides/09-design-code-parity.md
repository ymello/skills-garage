# 09 - Design/code parity audit

How to compare a Paper design system with the product that implements it, and keep them
aligned. This is a design-governance check, not code generation. Use it when the user
asks for a gap analysis, or after a design system has shipped for a while.

## Method

1. **Fix the sources.** Name the canonical Paper file (confirm it is the right project, not
   a similarly named one) and the code revision being compared. Note uncommitted changes.
2. **Inventory.** Pages/artboards in Paper vs routes/components in code. Build a coverage
   map: Paper page -> artboards count -> code location -> reading (covered / partial /
   placeholder / missing).
3. **Classify every finding.** Mark each as *Confirmed* (verified in code/specs) or *To
   check* (strong lead, nobody compared side by side). Never promote a lead to a fact.
4. **State method limits.** E.g. "compared inventories, not pixel by pixel; app not run".
5. **Prioritize** P1 (blocks release or risks data/work), P2 (visible drift), P3 (polish).
6. **Triage and recommend.** Classify first. Do not correct, migrate, publish, or generate
   code from the audit. A later, separate request is required before any of that work.

## What to look for

### Tokens
- Tokens in the canonical file missing in code (commonly letter-spacing). Compare motion,
  elevation, border width, and opacity against the spec when the file has no native token
  for them. If the session's file does store them, compare those stored values too.
- Hard-coded type sizes outside the scale (e.g. 11px/12px used where the scale says 13px).
- Raw hex outside tokens, including in base primitives (button, input, badge). Primitives
  should be 100% tokens. Document legitimate exceptions (email clients, brand mark SVG).
- Loose tracking/spacing utilities that match no token.

### Behavior drift
- Week start day (Sunday vs Monday) differing between design and product. Record the
  conflict. Do not change the design or the product from the audit; the owner decides.
- Overlays rendered inside animated regions (see `08-motion.md`).
- Labels in design vs labels in product.

### Coverage
- Designed screens with no spec or code (e.g. a whole secondary app or a set of mobile screens).
  These need a **product decision** (ship, defer, drop) before they become work.
- Routes with placeholder screens ("Coming soon") whose design already exists.
- Specs that claim "no reference" while the design now exists.

### Governance
- Status mismatches (a spec "Done" in one place and "Draft" in another).
- Incomplete spec packages; specs still pointing to a legacy design tool.

## Output format

A single document with: how to read it, coverage map, product gaps, domain-specific
divergences (feature-specific behavior), design system and token gaps, documentation gaps, a proposed
order of work, and decisions needed from the owner. IDs per finding (G-01, A-01...) with
evidence and priority.

## Rules

- A gap analysis does not authorize correction, migration, publication, or code generation.
  It feeds triage.
- If a later request changes the Paper file, follow the
  [Paper workflow](../../paper/references/workflow.md): read tokens first, small writes,
  and the session's own closing step. Do not invent a tool name here. An obvious execution
  fix follows the authorized spec. A material brand change still needs the owner.
- Don't reopen decisions already recorded; cite the decision.
- Keep evidence (tables, screenshots) next to the report.
