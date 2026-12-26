# Configuration-first gameplay

## Owner's design goal — December 26, 2026

A single Dreamhewn executable should be capable of reproducing the gameplay capabilities of Tyr Progression, Tyr Full Stack, Creatures of the Night, Tyr Utilities, Tyr Economy, and most of vanilla Minecraft through configuration. This is a capability and authoring goal, not a requirement for Minecraft mod binary compatibility, copied source code, assets, or exact game balance.

Configuration should describe gameplay in reusable terms, rather than naming a hard-coded special case for each Tyr feature. The engine implements the underlying operations once. Content packages compose them into working systems. Existing Tyr implementations serve as reference cases for requirements and acceptance tests; Dreamhewn has its own content definitions and engine.

## Capability test suite (initial sketch)

| Reference | What configuration should be able to express |
|---|---|
| Vanilla-inspired survival | Materials, block shapes and physical properties; items, inventory, equipment, tools, crafting, recipe processing, harvesting and loot; terrain generation, structures and biomes; farming, mobs, AI, spawning, combat, player needs, environmental rules, damage, enchantments, trading and signal networks. |
| Tyr Progression | Skills and paths, ranks, point or challenge-based advancement, event-driven counters, prerequisites, unlocks, abilities, permissions, transformations and hybrid compatibility; passive and active effects, toggles, resource and spell modifiers. |
| Tyr Full Stack | Configured machines, recipes, resource storage and transfer, timed operations, inputs and outputs, custom crafted blocks and gear, multiblock behaviors and material transformations; e.g. Geomantic Font-style reactions without a purpose-built class. |
| Creatures of the Night | Species, physiology, resistances, transformations, cures, factions, alliances, hostility, spawning, conditional behaviors, colony growth and resource economies; bosses and creatures assembled from reusable behavior definitions. |
| Tyr Utilities | Rules and quality-of-life options for harvesting, inventory, tooltips, display and controls, block updates, pickup, interactions, and conditional automation. Reusable engine or UI operations are preferable to one-off modules. |
| Tyr Economy | Currencies, item pricing, trade offers, shops, restocking, purchasing, selling, bounties and automated shop inputs; deterministic accounting, permissions and configurable exchange rules. |

## Architecture implications (proposed)

- Typed definitions for items, terrain, entities, components, resources, rules, recipes, effects, behavior, views, events and conditions. Stable identities, explicit dependencies, and versioned saves are necessary for independently authored packages.
- Declarative event/condition/action rules and state machines for behavior. Provide deterministic arithmetic and queries, with composable effect primitives. Avoid busy polling: schedule activity specifically when state changes or a timer is due.
- The official stock game should exercise the same public configuration surface as third-party content. Adding another hard-coded special content type to the executable is a capability gap to evaluate, not the default design pattern.
- Reserve native code for foundational engine capabilities (voxel storage, rendering, physics, persistence, networking, and efficient generic systems). A code-extension API may remain available for genuinely new operations, but a reference configuration case does not pass if it silently depends on a bespoke plugin containing the missing gameplay logic.
- Keep authoritative simulation and validation on the server, including single-player local servers. Interface, assets and UI definitions should remain independently configurable wherever appropriate.

## First practical proof

Start with a small survival world and a minimal reusable machine/reaction system. Author a Geomantic Font-like machine with retained material inputs and a timed output using configuration only. A second author independently adds a new shaped block and reaction without editing the first package or rebuilding the executable. Measure actual scheduled evaluations and idle behavior, not merely visible output timing. Then grow the test suite across the six reference areas rather than trying to port all existing Tyr content before the engine works.

Work remains conceptual: the configuration language, supported primitives, module loading, boundaries, and exact definition of "most" vanilla are open design decisions.

All rights reserved.
