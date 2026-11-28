# RUSTFALL — build spec

A browser voxel sandbox where **gravity is a switch**. You mine and place blocks on
floating islands of rusted iron, and when you flip gravity the world flips with you:
loose blocks fall the other way, and the island you were standing on becomes a ceiling.

Not Minecraft. No infinite terrain, no creepers, no day/night cycle, no crafting grid.
The whole game is one mechanic done properly: **up and down are the same thing**.

## Why it is fun

- You are always one keypress from falling into the sky.
- Islands are two-sided: the underside is a second mine you can only reach after flipping.
- Ore grows on the underside. To get it you must flip, and flipping drops your tower.
- The tension is that your own structures become hazards: a placed block is a bomb
  the moment gravity changes.

## Core loop

1. Stand on an island top, mine rusted blocks, place blocks to reach ore veins.
2. Press **Space** to flip gravity. You fall upward, land on the island's underside.
3. Underside blocks are richer: ember ore, which is the score.
4. Flipping drops every loose block. Rebuilding is the cost of greed.
5. Run ends when you fall past the sky floor (or reach the ember quota for a "clean run").

## Rules that must be exact

- Gravity is a single field `g` with value `+1` (down) or `-1` (up).
- Player velocity along the gravity axis accumulates toward `g`.
- Jump impulse is `-g * JUMP`, so jumping always pushes away from the surface you stand on.
- A block is **anchored** if it is part of the original island (flag on the voxel),
  otherwise it is **loose**. On flip, loose blocks lose support and fall along `g`.
- Collision is axis-aligned against the voxel grid, one axis at a time.
- No fall damage. Falling past `SKY_FLOOR` (y > 96 or y < -96) ends the run.

## Controls

- `WASD` move on the plane perpendicular to gravity
- Mouse look, `Space` flip gravity, left click mine, right click place
- `R` reset run

## Art direction

- Palette: rust `#B4613A`, copper verdigris `#3E7A6B`, ember `#E8A33D`,
  ash `#1B1A22`, bone `#D9D2C3`, sky dusk `#2B1E33 → #7A3F45`.
- Flat-shaded voxels, per-face shading by normal, no textures.
- Fog toward the sky color so islands read as floating in depth.
- Particles when a block is mined: 6 small cubes, ember colored for ore.
- Every placed block makes a short WebAudio click; flip makes a low whoosh. No audio files.

## Stages (do them in order, stop after the stage I name)

**Stage 1 — the mechanic.**
`game/src/player.js`, `game/src/world.js`, `game/src/input.js`, `game/src/config.js`.
Floating islands, gravity flip, movement, jump, collision, block break/place, run end.
Keep rendering minimal here: flat colors are fine.

**Stage 2 — the look.**
`game/src/render.js`: per-face shading, fog, dusk sky gradient, island silhouettes,
particles, HUD with ember count and current gravity arrow.

**Stage 3 — the sound and the finish.**
WebAudio clicks and flip whoosh, title card, clean-run screen, `?shot=` scenes in
`game/src/shots.js` matching `shots.json`.

## Hard constraints

- No external libraries. No network requests. ES modules only, as the starter has them.
- Keep `main.ts`, `serve.ts`, `vendor/` unchanged.
- `node main.ts` must still build to the output dir after every stage.
- Do not copy Minecraft assets, names, or UI.

## Acceptance for stage 1

- `node serve.ts` then open the page: you can walk, jump, mine, place.
- Space flips gravity and the camera rolls to match within one frame.
- Loose blocks fall on flip and settle; anchored ones never move.
- Falling past the sky floor shows a dead state.
