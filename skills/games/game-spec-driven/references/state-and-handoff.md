# State and handoff

Use the repository's existing state, decision, validation, and coordination
files. Create new files only when the user requests initialization and no
equivalent source exists.

## State record

Keep current state compact and evidence-based:

- active milestone and feature;
- strongest verified delivery state;
- accepted decisions with links to their records;
- blockers and required owner action;
- known defects and risks;
- next authorized gate;
- deferred ideas that are explicitly outside current scope.

Do not turn state into a chronological journal. Put reusable operational lessons
in `SCRATCHPAD.md` (skill `scratchpad`), accepted choices in the decision record, and detailed
test results in validation evidence.

## Handoff record

When another agent, tool, or contributor will continue the work, include:

- objective and scope;
- source documents and decisions used;
- files, scenes, prefabs, or assets changed;
- implementation state;
- compilation, runtime, Console, build, and playtest evidence;
- uncommitted or concurrent changes and their ownership;
- unresolved questions and blockers;
- exact next action and verification step.

Do not claim that a saved file, generated asset, or clean compilation proves
gameplay behavior. Do not omit failed or unrun checks.

## Resume protocol

Before continuing:

1. Read repository instructions and current state.
2. Inspect version-control status and diffs.
3. Confirm that the handoff still matches the working tree and runtime.
4. Recheck drift-prone facts, such as Editor state, build target, dependencies,
   connected services, and test environment.
5. Continue only the next authorized outcome.
