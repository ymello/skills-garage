# Validation and playtests

Validation depth must match the claim being made.

## Evidence ladder

1. **Structural:** required files, assets, references, and configuration exist.
2. **Compilation:** scripts, shaders, and content pipelines compile or import.
3. **Integration:** the behavior is connected to the intended scene, prefab,
   build, device, service, or content path.
4. **Behavior:** success, failure, interruption, and recovery satisfy observable
   acceptance criteria.
5. **Performance:** the target build meets relevant frame-time, memory, loading,
   and content budgets.
6. **Playtest:** a defined player session produces observations about the
   experience hypothesis.
7. **Product evidence:** repeated evidence supports value for the intended
   audience and context.

Passing an earlier level does not imply later levels.

## Technical validation plan

For each requirement, record:

- environment, scene, build, device, and version;
- initial state and test data;
- exact player or tester action;
- expected observable result;
- actual result;
- supporting evidence;
- status: pass, fail, blocked, or not run.

Use automated tests for deterministic rules and regressions. Use runtime
observation for animation, camera, input, physics, integration, and presentation.
Use profiler or target-device evidence for performance claims.

## Playtest plan

A playtest should answer a named question. Record:

- hypothesis;
- target player or tester limitations;
- build and scenario;
- what the facilitator says and deliberately does not explain;
- behaviors to observe;
- measures, such as completion, time, errors, route choices, resource use, or
  voluntary return;
- qualitative questions asked after play;
- result and confidence;
- next decision.

Do not treat the implementer's successful run as independent usability evidence.
Do not infer fun from task completion alone.

## Game-feel and balance

Game-feel validation requires direct play on the intended input method. Capture
the tuning values and build used so observations can be reproduced.

Balance claims usually require repeated runs, multiple strategies, or player
data. One successful encounter proves feasibility, not balance. Separate
intentional difficulty from unreadable feedback, control friction, bugs, and
missing knowledge.

## Visual and audio validation

Check readability in motion and at the real gameplay camera, not only in an
asset preview. Exercise relevant lighting, screen sizes, color-vision needs,
mix conditions, and effect density. A polished still image does not prove that a
combat state is readable.

## Closure report

Report:

- requirements exercised and their results;
- environment and build tested;
- defects or deviations;
- technical validation achieved;
- playtest evidence achieved;
- hypotheses still open;
- exact next gate.

Use "not tested" rather than assuming a result. A failed hypothesis is learning,
not a reason to relabel the outcome as success.
