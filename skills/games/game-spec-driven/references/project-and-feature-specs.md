# Project and feature specs

## Existing repositories

Read the repository's authority files and use its canonical locations. Do not
create a second GDD, roadmap, state file, or decision log because a template
suggests a different path.

Separate observed facts, hypotheses, proposals, accepted decisions,
implementation state, and validation evidence.

## New game projects

When the user asks to initialize a game project and no equivalent documents
exist, capture only the information needed for the next gate:

- player fantasy and target audience;
- target platform and input method;
- camera and presentation assumptions;
- session structure and expected duration;
- core loop and failure or success conditions;
- three to five design pillars;
- progression, economy, or persistence boundaries;
- art and audio direction at the fidelity needed now;
- engine, performance, accessibility, and production constraints;
- explicit exclusions;
- open decisions;
- next playable gate.

A minimal optional structure is:

```text
.specs/
|-- project/
|   |-- GAME.md
|   |-- ROADMAP.md
|   `-- STATE.md
|-- features/
|   `-- feature-name/
|       |-- spec.md
|       |-- gameplay-design.md
|       |-- technical-design.md
|       |-- tasks.md
|       `-- validation.md
|-- experiments/
|   `-- experiment-name/
|       |-- hypothesis.md
|       `-- results.md
`-- quick/
```

Create only the files the current request needs.

## Milestones as learning gates

Roadmaps should describe evidence, not just feature accumulation. Use only
milestones relevant to the project:

- **Concept gate:** central fantasy, audience, and differentiator are coherent.
- **Mechanic prototype:** one uncertain interaction is playable.
- **Core-loop prototype:** the shortest repeatable loop can be completed.
- **Vertical slice:** representative quality and production path are proven.
- **Alpha:** required systems and content paths exist end to end.
- **Content complete:** planned content is integrated.
- **Beta:** release-critical defects, performance, and usability are the focus.
- **Release candidate:** platform and shipping gates pass.

Do not schedule later milestones as approved work when only the next gate has
been authorized.

## Feature specification

Start with the player-facing outcome. Use this compact form:

```markdown
# Feature name

## Status
Proposed | Decided | In implementation | Technically validated | Playtested

## Player outcome
What the player can understand, decide, or do.

## Current evidence
Facts from the game, repository, prototype, or approved product documents.

## Scope
- In
- Out

## Rules and states
Inputs, state transitions, resources, failure, recovery, and edge cases.

## Requirements
- FEAT-001: WHEN ... THEN ...

## Experience hypothesis
We believe ... because ... We will learn by ...

## Validation
Technical checks, runtime scenario, and playtest observation.

## Open decisions
Choices that require approval or evidence.
```

## Match criteria to the feature type

- **Gameplay mechanic:** input, rules, feedback, consequence, interruption, and
  recovery.
- **Game system:** state ownership, interactions, limits, persistence, and
  failure behavior.
- **Level or content:** player path, encounter purpose, readability, reuse,
  variation, and authoring cost.
- **Game UI:** controller or pointer flow, states, readability, accessibility,
  and recovery.
- **Art or audio:** gameplay readability, direction, runtime integration,
  performance budget, and fallback behavior.
- **Tooling or pipeline:** author workflow, repeatability, validation, failure
  recovery, and generated artifact ownership.
- **Online feature:** authority, latency, disconnects, abuse, privacy, and
  operational requirements. Do not introduce online scope implicitly.

Acceptance criteria must be observable. Do not write "the mechanic is fun" as
a deterministic requirement. Put that claim in the experience hypothesis and
define how it will be playtested.
