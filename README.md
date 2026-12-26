# Dreamhewn

*Carve a world from your imagination.*

Dreamhewn is a planned voxel sandbox game with a native compiled engine, detailed building and terrain, and modding as a first-class design goal.

## Initial design direction

- A hierarchical voxel representation: uniform geological volumes remain compact, subdividing where caves, ore veins, mining, or construction introduce detail.
- Candidate 64 × 64 × 64 meter streaming chunks, with smaller internal regions for efficient rendering and simulation updates.
- Material-specific behaviors, including solid terrain, granular sand and gravel, and flowing liquids. Sleeping regions should avoid unnecessary simulation work.
- A data-driven gameplay layer and extension API so independent mods can introduce new content and mechanics without rebuilding the base engine.

The central acceptance goal is to reproduce Tyr Progression, Full Stack, Creatures of the Night, Utilities, Economy, and most vanilla Minecraft gameplay using configuration alone on one Dreamhewn executable. See [configuration goals and reference cases](docs/CONFIGURATION-GOALS.md).

Engine language, detailed data structures, rendering technology, mod API, and gameplay are still design questions. This repository does not yet contain a playable game.

## Rights

All rights reserved. This is a proprietary game project; no open-source license is granted.
