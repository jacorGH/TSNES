# Touch-SNES: notes for the next run

Written 30 December 2026. Start the next session by reading this file.

## Done in this version

- Characters stand upright, and the light treats them as cut-outs, so a shadow has the character's own shape.
- Walls are measured from the line where they meet the floor. That height map is what light and shadows travel through.
- Pots, barrels and pillars can be spun into solids. Crates, tables, boulders, stairs and roofs have shapes too.
- When the camera turns, the floor hidden behind objects and walls is filled in from matching floor nearby.
- New tools in the Light studio's Paint tab: Wall base and 3D shape. In the Auto tab: Find walls, flames and water.
- Settings, under Battery: Keep the screen awake while playing (`awakeTick`). On by default, and it lets go while a menu is open.
- Thunderstorm: a mood in the Light studio, and a weather choice in Setup that works without Lighting. `stormTick` runs it, `gameFlash` spots the game's own lightning, `stormLight` adds the flash to the light. Strikes are limited to two pulses and kept apart on purpose, for people sensitive to flicker.
- See-through layers such as clouds and mist lie on the scene in 3D (`veils`). Layers tab, See-through, sets it by hand and is saved as `depth.layers[n].veil`.
- Match the scene turns into a thunderstorm while the game makes its own lightning (`ownStorm`).
- Rain leaves the ground wet, with puddles that reflect lamps (`uWet`). New weather: fog (`fogDraw`). New light source: a full day every 24 minutes.
- Lamps tab: a lamp can belong to an object. Tap one torch and every copy in the game burns, flipped ones included, and `lampSeek` finds ones drawn differently in the same flame colors. Single lamps can be duplicated, or put on every match.

## Left to do, most useful first

1. Play it on the iPhone and note speed, heat and anything that looks wrong. All testing so far was in a desktop browser at phone sizes.
2. Try the automatic wall finder on more games. Known gaps:
   - Small pools, two tiles high or less, aren't recognized as water.
   - If the tile on top of a wall also shows up just below that wall, the top can stay flat. Paint it with Wall top to fix it.
   - It works best after walking around the room, because it learns the floor from where the character has stepped.
3. Check See-through layers and storms against real games; so far they've only been tested on test cartridges.
4. Diagonal walls. Wall base follows level lines and steps, not slanted ones.
5. Floors at different heights: ledges you can walk on top of, and bridges you can walk under.
6. Turn a character with the camera, so its side or back shows. Right now the picture always faces you.
7. Game Boy games have moods only, with no walls or shapes. Game Boy Advance has no lighting yet.
8. Round shapes only look solid while Lighting is on. In plain 3D they are still flat cut-outs.

## For whoever edits the code

- iOS 26 blurs the top of home-screen apps. `#cap` is the solid strip that fills that band, and `--top` is where content may start. Use `var(--top)` instead of `env(safe-area-inset-top)` for anything near the top edge.
- Everything is in `index.html`. Edit it directly; there is no build step for it. `build.yml` only builds the emulator cores, when `bridge.cpp` changes or when run by hand.
- Reading the scene: `compose3D`, then `raiseWalls` (wall heights from the foot), `groundMap` (the scene seen from above), `borrowFloor` and `underWalls` (floor behind things), `standProps` and `paintSpriteCards` (upright characters and props).
- Light: `RT_TRACE` is the tracer, `rtCast` lists who casts shadows, `roundOf` and `rtRound` make the round solids, `wallLean` sets how far walls lean back.
- Studio tools: `buildWall` (Wall base), `findWalls` (Auto), `objectAt` (one tap finds the whole object), `shapeTiles` and `applyShape` (3D shapes), `scanTiles` (cuts objects out of the floor).
- Object lamps: `lampPick` (what a tap selects), `lampSeek` (look-alikes), `objLights` (their light), `flick` (flicker). `depth.lamp[tile]` = `{o: lamp, m: which colors burn, a: found by itself}`, settings in `rt.objs`.
- Saved with each game: `depth.solid[tile]` is 1 round, 2 box, 3 dome, 4 stairs, 5 roof. `depth.maps[tile]` holds `h` height, `g` glow, `s` shine, `c` cut-out, and `w` wall part (1 front, 2 top, 3 roof).
