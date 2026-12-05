# Gameplay and technical design

Create a design document only when the feature contains meaningful choices,
interactions, or risks. Keep gameplay intent distinct from implementation.

## Gameplay design first

Describe:

- player intention and available information;
- input and timing;
- rules and state transitions;
- resources spent, gained, or placed at risk;
- visual, audio, and haptic feedback;
- success, failure, interruption, and recovery;
- interactions with enemies, allies, level geometry, inventory, progression,
  and other relevant systems;
- tuning parameters and expected ranges;
- exploits, degenerate strategies, and accessibility considerations;
- what the prototype must teach the team.

For a core loop, show the decision that causes the player to continue, stop,
change strategy, or accept risk. A sequence of actions without a decision is
usually a flow, not yet a compelling loop.

## Level and encounter design

Define the purpose of each space before its decoration:

- approach and information preview;
- navigation choices and landmarks;
- safe, pressured, and recovery spaces;
- sight lines, cover, choke points, hazards, and traversal;
- enemy source, timing, and escalation;
- reward placement and optional risk;
- return path or state change after completion;
- how the player reads the intended possibilities;
- authoring and replayability cost.

Choose handcrafted, modular, procedural, or hybrid construction based on the
question being tested. Procedural generation is not a substitute for proving a
good encounter grammar.

## Game-feel contract

For movement, aiming, combat, camera, or interaction work, identify relevant
feel parameters such as acceleration, anticipation, hit pause, recoil, recovery,
camera response, animation timing, sound, particles, and input buffering.

Treat numeric values as tuning hypotheses unless accepted and playtested. Keep
them data-driven when iteration speed matters, but do not build a general tuning
framework before a second real use exists.

## Technical design second

After gameplay behavior is clear, document only the structure needed to build
and verify it:

- runtime components and ownership;
- state and data boundaries;
- engine assets, scenes, prefabs, resources, or content definitions;
- events and contracts between systems;
- save, network, or platform boundaries already in scope;
- error and recovery paths;
- test seams and runtime observability;
- performance and content budgets;
- migration or compatibility constraints;
- existing code and assets to reuse.

Prefer the target engine's established patterns after inspecting the repository.
Do not invent packages, APIs, project conventions, or scene structure.

## Prototype versus production

Label shortcuts explicitly:

- placeholder art or audio;
- hard-coded tuning used only to answer the hypothesis;
- temporary scene or test harness;
- missing persistence, networking, tooling, polish, or accessibility;
- known cleanup required before production.

A prototype can be successful even when the hypothesis fails, provided it
produces reliable learning. Do not silently convert prototype shortcuts into
production architecture.
