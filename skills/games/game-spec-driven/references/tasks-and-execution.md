# Tasks and execution

## Slice by playable outcome

Prefer a thin vertical slice over horizontal subsystem layers. A first task
should make one behavior observable in the runtime, even with placeholders.

Each task should identify:

- **Outcome:** what changes for the player or content author.
- **Location:** code, scene, prefab, asset, data, or document expected to change.
- **Dependencies:** verified prerequisites.
- **Reuse:** existing patterns or assets to inspect first.
- **Requirement:** the spec identifier it serves.
- **Done when:** observable acceptance criteria.
- **Evidence:** test, runtime observation, capture, profiler result, or playtest.
- **Exclusions:** tempting adjacent work that remains out of scope.

Split a task when it has more than one independently verifiable outcome, when
failure would obscure the cause, or when multiple contributors would edit the
same high-conflict asset.

## Useful execution order

Adapt this order to the feature:

1. Establish an isolated test scene, harness, or reproducible state when needed.
2. Implement the smallest rule or state transition.
3. Connect input or trigger.
4. Add readable temporary feedback.
5. Exercise success, failure, and recovery paths.
6. Integrate with the real scene or content path.
7. Run technical validation.
8. Conduct the defined playtest when the claim requires it.
9. Update state and decision records only when evidence changed them.

## Engine and asset safety

- Inspect project structure, engine version, packages, scenes, prefabs, and
  existing conventions before editing.
- Treat Editor actions and filesystem changes as one shared working tree.
- Do not overwrite unfamiliar scenes, prefabs, imported assets, or settings by
  name alone.
- Avoid editing generated caches and engine-owned transient directories.
- Use the real Editor, device, or target build when the behavior depends on it.
- Preserve user-owned and concurrent changes.

For Unity repositories, compile scripts, enter Play Mode, inspect the Console,
save intended scenes and assets, and review serialized diffs. Use Unity MCP when
available, but do not mistake MCP connectivity for gameplay validation.

## Scope control

Do not add multiplayer, persistence, analytics, monetization, procedural
generation, final art, generalized frameworks, or content scale unless the
current feature requires and authorizes them.

External assets and packages require provenance, license compatibility,
technical fit, and explicit approval when they add a dependency.

## Commits and delegation

Commit only when the user requests it or the active repository workflow already
authorizes it. Review the staged scope before committing. Never push without
authorization and destination verification.

Use sub-agents only when the user or active instructions authorize delegation.
Parallel work must avoid shared scenes, prefabs, generated project files, and
other conflict-prone assets.

## Stop conditions

Stop and surface the decision when:

- a product choice changes the player experience materially;
- the task requires unapproved scope or a new dependency;
- canonical sources conflict;
- a required runtime or asset is unavailable;
- evidence disproves the current design assumption;
- continuing would overwrite or entangle unfamiliar work.

Do not continue into the next roadmap phase because the current task passed.
