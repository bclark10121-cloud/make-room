# Make Room: backlog

Updated 2026-12-17. BC decides the order.

## Done

- 0.1.0 The first room (2026-12-16). A chalk hill to dig. Coal and ironstone in topsoil and clay. Wall jumps and free Rope. The trader's card asks for a room 3 wide and 2 tall. Dig it, invite the trader, a white chimney smokes on the grass and the trader buys your lumps at the door. A bigger sack in the shop. The Down the shaft start screen, the Pick in the ground icon, five save slots and the standard Settings.
- 0.2.0 The digger (2026-12-17). The digger is a rendered 3D toy model now: 41 frames in 10 moves (stand, walk, dig sideways, dig down, jump, fall, land, wall slide, wall kick and Rope), made through Gemini and Meshy and rendered in Blender. The pick swing lands on each hit. The sack on the back grows as it fills. The lamp glows softly. The start screen digger rides the lift in the new look.
- 0.2.1 The calmer walk (2026-12-17). The digger walks at about 4 strides a second instead of 6. His feet slide a little. A number in `data/tuning.json` (`look.walk_cadence`) sets it.

## Now

- 0.3 The ground. Next, on BC's go.

## Asked for by BC, not built yet

- Painted pictures for the rocks and the ground (2026-12-16 night). Release 0.3 The ground.

## Release plan (from `ideas/n3/PLAN.md`)

- 0.3 The ground: painted pictures for topsoil, clay, chalk, gravel, stone and the ore lumps.
- 0.4 The ridge: a second family and the room shapes that follow.
- 0.5 The lift: a lift down the main shaft. Rope came early, in 0.1.
- 0.6 Loose ground: gravel that slides when you dig under it.
- 0.7 Stone: hard ground that needs the better pick.
- 0.8 Finds: odd things in pockets of the hill, and the Journal.
- 0.9 The well: the deepest family and the spring.
- 0.10 The look: the rest of the art.
- 0.11 The hook: the page, the Shelf and the store pictures.

## Ideas to choose from (BC picks by number)

1. The next hill. A second hill across the valley with its own grounds. Needs BC's yes on the first (G4.13).
2. Below the water table. A pump keeper drains the flooded layer one room at a time. BC's pick for the area after the first hill (2026-12-16).
3. Mine carts. Lay rails along a level tunnel for a fast ride sideways.
4. Stairs. Carve steps in place of a shaft. Slow to dig, easy to walk up with a full sack.
5. A peddler. Moves into any empty room for one day and pays double for one kind of lump.
6. Water channels. Lead the spring into rooms. A laundry and a bath house want it.
7. The digger's own room. One room you carve for yourself. It holds the journal and the records. Nothing to furnish.
8. Night on the hill. Windows glow and night animals come out in the pockets.
9. Winter. Snow on the grass. Families on the ridge ask for rooms below the frost.
10. Chimney pots. Each family's chimney gets a pot from the player level rewards.
11. A dog that digs beside you and sniffs out finds. Flag: N8's dog already barks at loads.
12. Old diggers' notes. Scraps in the pockets tell how the hill was first dug.
13. Photo mode (K10) of the whole hill in cross section.
14. The Christmas toggle (G4.5): lights down the lift shaft and snow caps on the chimneys.

## Review notes from 0.1.0 (G7.14, small fixes for BC to pick)

- A held button carries over when a pause closes. A or Space that closes the talk box or the shop can jump, and B that closes the Menu starts filling Rope.
- When every grass cell over a home is already dug, the chimney floats over the open shaft.
- The key names in How to play are fixed text. They do not follow Change controls (G5.22). The hints do.
- A hand edited save can build a home over solid ground. It does not crash.
- `project.godot` lists the feature tag 4.6 while the game builds on Godot 4.7.2.
- The page says "chalk hill", but 0.1 has no chalk layer yet. The chalk comes with the deeper ground.

## Review notes from 0.2.0 (G7.14, small things for BC to pick)

- The lamp light and the lump target ignore the short landing squash, so for 0.14 s after a moving landing they sit 2 to 3 units off the drawn digger.
- The sheet has no gap between cells. Nothing bleeds at phone size, but a 2 pixel gap would make mipmaps safe at every size.
- The sheet imports lossless, not VRAM compressed (E3.3 lists VRAM compression). Fine for 2D art, worth a look if memory gets tight.
- `digger_art.gd` can load a raw sheet from outside `res://` for the test stub. Only the tests use it. It could move into the test.
- In the Rope pose the raised near arm hides the face.

## Later

- A sideways hill: dig into a cliff face, not down.
- Families that visit each other along the tunnels you dug.
- The other assists (G4.12): Soft ground, Room guide and Slow slide.

## Not planned (they break the pillars)

- Foes, bosses, health and loss on death (G4.1, pillar 3).
- A lamp or air that runs out (pillar 3 and Home by Dusk's energy bar).
- A hookshot or jetpack (the reference and Home by Dusk's hook).
- Bombs, dynamite and the drill (the reference).
- Bought teleporters and tool cogs (the reference).
- Steam robots, a western town or a gold rush (the reference and Sundown Row).
- An ancient machine or lost race at the bottom (the reference).
- Furniture, rent, needs bars and feeding (chores).
- Purchases, ads and wait timers (G6.13).

## Decisions from BC

- 2026-11-16: N3 on the ideas list, like SteamWorld Dig, with no enemies and no fall damage.
- 2026-12-16: "lets build a new game from out github backlog like steamworld dig 1 and 2. take time to define the gameplay, features, and way to seperate it from the original game". N3 picked to plan.
- 2026-12-16, night: "A Make Room". The core is picked.
- 2026-12-16, night: "Yes, build it". The look and sound page went live: https://bclark10121-cloud.github.io/bc-decisions/2026-12-16-n3-look-and-sound/
- 2026-12-16, night: the look and sound picks. Pick in the ground icon, the blue work jacket digger, one digger, a chalk hill, Down the shaft, dusk blue and ember, Coustard, clean toy render, The town on the shaft, Fireflies and Stardust, Pleasant Porridge, Clay and wood, Free rope, Push to dig, "Dig a room the right size and someone moves in.", Make Room, Below the water table next.
- 2026-12-16, night: "Yes, start 0.1". Brief approved. The game starts.
- 2026-12-16, night: "in the next release, we need a higher resolution and better animated main chararacter and then start adding background images for rocks and ground". Then "After 0.1 ships". 0.1 ships with the drawn toy look. 0.2 is the new digger, 0.3 the rock and ground pictures. The ridge moves to 0.4.
- 2026-12-17: "Start 0.2". 0.2 The digger starts.
- 2026-12-17: "Calmer walk first". 0.2.1 The calmer walk comes before 0.3: about 4 strides a second, a little foot slide.
