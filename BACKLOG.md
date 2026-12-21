# Make Room: backlog

Updated 2026-12-18. BC decides the order.

## Done

- 0.1.0 The first room (2026-12-16). A chalk hill to dig. Coal and ironstone in topsoil and clay. Wall jumps and free Rope. The trader's card asks for a room 3 wide and 2 tall. Dig it, invite the trader, a white chimney smokes on the grass and the trader buys your lumps at the door. A bigger sack in the shop. The Down the shaft start screen, the Pick in the ground icon, five save slots and the standard Settings.
- 0.2.0 The digger (2026-12-17). The digger is a rendered 3D toy model now: 41 frames in 10 moves (stand, walk, dig sideways, dig down, jump, fall, land, wall slide, wall kick and Rope), made through Gemini and Meshy and rendered in Blender. The pick swing lands on each hit. The sack on the back grows as it fills. The lamp glows softly. The start screen digger rides the lift in the new look.
- 0.2.1 The calmer walk (2026-12-17). The digger walks at about 4 strides a second instead of 6. His feet slide a little. A number in `data/tuning.json` (`look.walk_cadence`) sets it.
- 0.3.0 The ground (2026-12-17). Painted topsoil, clay and edge stone in play, a soft wave where topsoil meets clay and the ground faintly on dug walls. Six painted coal and ironstone lumps. The start screen rides down through painted topsoil, clay, chalk, gravel and stone. Made through Gemini and `tools/ground/make_ground.py`.
- 0.4.0 The ridge (2026-12-17). Two families wait on the grass with their carts beside the trader. Up to three cards show at once and a room goes to the first card it fits. Nell's lot takes a room 3 by 2 anywhere. Ada's lot wants the room next door to Nell's, one wall between and the floors level. Each family brings a gift of 20 coins, says a line when it moves in and gets its own piece at home: a drawer cot and a teapot table. Next Door is earned when Ada moves in.
- 0.5.0 Sell and upgrade (2026-12-18). The loop is dig, sell, upgrade and dig deeper. Chalk lies under the clay, too hard for the first pick. The smith moves into a room you dig, opens a forge and sells the honed pick (80) and the steel pick (82). The steel pick breaks chalk. The chalk holds flint (5), thunderbolts (7) and shepherd's crowns (13). The trader sells sacks of 12, 18 and 25. The hill is 50 by 48, and old hills keep their homes and digging. Notes show again.
- 0.6.0 Lamp and boots (2026-12-18). The lamp maker and the cobbler join the ridge and open shops in rooms you dig. The bright lamp (300) lights 5 cells and the twin wick lamp (360) 6, so lumps show from further off. The hobnail boots (110) kick higher off walls and the laced boots (140) jump higher. The first lamp and boots need the steel pick. Every neighbor says a home line when they move in. A button held from closing a talk, a shop or the Menu waits for a release.
- 0.7.0 The town (2026-12-19). Room building is gone. The trader, the smith, the lamp maker and the cobbler sell from four little houses on the grass beside the start shaft, all open from the start. Rope lands at the trader's door. Nell's lot and Ada's lot left. Five new achievements. Lamps 500 and 520, boots 130 and 200. The start screen shows the town at the top of the ride.
- 0.7.1 Dig up (2026-12-19). Push up to dig the cell over your head, standing or by a wall, where the digger holds on while the pick works. The start jump reaches 2.42 cells and the start kick 2.65, so a 2-cell step, a 3-wide shaft, a lone rock and a closed pit no longer trap you. Hobnail boots kick 3.27 and laced boots jump 3.01. W and Up dig up when the pick can break the ground overhead, else jump.

## Now

- Next: BC's pick. 0.8 Stone is next on the plan.

## Asked for by BC, not built yet

- None. The painted rocks and ground (2026-12-16 night) shipped in 0.3.0.

## Release plan (the sell and upgrade loop, BC 2026-12-17, the surface town, BC 2026-12-18, `ideas/n3/PLAN.md`)

- 0.3 The ground: done in 0.3.0.
- 0.4 The ridge: done in 0.4.0. Two families, the next door rule and gifts.
- 0.5 Sell and upgrade: done in 0.5.0. Lumps worth more the deeper you go, the chalk layer under the clay, the smith and the pick line, the sack line up to 25.
- 0.6 Lamp and boots: done in 0.6.0, two steps per line. The third lamp and boots come with 0.8 Stone. The lamp maker (see lumps further) and the cobbler (a higher wall kick, a faster climb).
- 0.7 The town: done in 0.7.0. Shops in houses on the grass, room building gone. The lift is dropped with the rooms.
- 0.8 Stone: the stone layer, the third pick and a deep lump. Loose gravel may join here.
- 0.9 Finds and the journal.
- 0.10 The well, then the look, then the hook.

## Ideas to choose from (BC picks by number)

1. The next hill. A second hill across the valley with its own grounds. Needs BC's yes on the first (G4.13).
2. Below the water table. A pump keeper drains the flooded layer one room at a time. BC's pick for the area after the first hill (2026-12-16).
3. Mine carts. Lay rails along a level tunnel for a fast ride sideways.
4. Stairs. Carve steps in place of a shaft. Slow to dig, easy to walk up with a full sack.
5. A peddler. A cart parks on the grass for one day and pays double for one kind of lump.
6. Ladders. A shop sells ladders you place in a shaft for an easy climb with a full sack.
7. A fifth house. A finds keeper who buys rare finds and fills the journal.
8. Night on the hill. Windows glow and night animals come out in the pockets.
9. Winter. Snow on the grass and on the town roofs.
10. Chimney pots. Each house's chimney gets a pot from the player level rewards.
11. A dog that digs beside you and sniffs out finds. Flag: N8's dog already barks at loads.
12. Old diggers' notes. Scraps in the pockets tell how the hill was first dug.
13. Photo mode (K10) of the whole hill in cross section.
14. The Christmas toggle (G4.5): lights on the town houses and snow caps on the chimneys.

## Review notes from 0.1.0 (G7.14, small fixes for BC to pick)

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

## Review notes from 0.3.0 (G7.14 and the look check, small things for BC to pick)

- The topsoil is a medium brown, lighter than the near black topsoil in the approved hill picture. A tint number in `data/hill.json` or a darker source picture would fix it.
- On the start screen the gravel band reads close to cobbles, and upright the clay to chalk join reads a little hard.
- A floor lump after a reload may show another of its three pictures, once, at load. Saving the picture would add one field to the save.
- Not yet tried on a phone's graphics chip. Check the painted ground on BC's phone.
- `make_ground.py --check` checks the mipmaps but not the lossless import setting.
- `art_src/ground/chalk.jpg` and `art_src/ground/draft/chalk.jpg` are the same file, stored twice (0.5 MB).
- The start screen's chalk span and join blend numbers are code constants in `title_art.gd`, like the rest of that scene.
- Two readers of `data/ores.json`: `hill.gd` for play and `HillArt.ore_defs()` for the cart.

## Review notes from 0.4.0 (G7.14 and the gate, small things for BC to pick)

- Ada's lot can still wait for good if wide holes sit on both sides of Nell's home at its floor, or if Nell's home sits between the trader's home and the hill's edge. Holes cannot be filled. A room above or below Nell's, or a way to fill a hole, would end it.
- A cart pushed off a shaft can end up a few cells from its family. Moving the family with its cart needs a different rule.
- The test browser draws in software at 5.0 frames a second right after a new game, down from 7.0 in 0.3.0. The families add draw calls. Check on BC's phone. Drawing each person in one pass would help if it shows.
- When the phone is upright, the big card reaches into the left half of the screen, where the thumb moves.
- The trader's cart can stand close to the Rope post.
- The Tester carve command leaves cells dug when a try fails. It never uses the side that holds Nell's door.
- Two of the still stars in the sky sit close to the HUD and read like stray dots.

## Review notes from 0.5.0 (G7.14 and the gate, small things for BC to pick)

- The honed pick (80) and the steel pick (82) cost almost the same. The pace check sets them. Tune after BC plays.
- The big sack (550) and the huge sack (1400) take a long dig. The pace bot reaches the huge sack at about 14 bot minutes.
- In a 0.4.0 hill, rows 22 and 23 were clay and load as chalk now, with new chalk lumps. A half dug clay cell there becomes chalk with 1 hit left.
- Straight Down now needs the steel pick, because its row is the first chalk row.
- The smith's home line never shows. Only a neighbor without a shop says its home line. The trader's line was already unused.
- The bottom row 47 is diggable chalk. The world below it counts as solid, so nothing falls out.
- `check_ore_values` in `dig_check.gd` names a want table (flint 6, thunderbolt 12, crown 25) but checks only the order. The data says 5, 7 and 13.
- `check_no_stuck` counts lumps in cells the trader's and smith's rings later wall in. The 1.25 margin covers it.
- Chalk outside the lamp reads mid gray. The lamp shows it white.

## Review notes from 0.7.1 (G7.14 and the gate, small things for BC to pick)

- The dig up swing uses the side dig frames with the pick raised. New Blender frames would read better.
- On the keyboard, W plus D under breakable ground digs up, not sideways. The up-over-sideways rule covers the stick, touch and the D-pad only.
- A player who put W on another action in 0.7.0 and kept Up on Jump loses Up from Jump.
- Digging up a hard cell can be held past a second with no Toggle row (G5.23), the same as digging down.
- With the higher kicks a 3-wide shaft climbs as fast as a narrow one.
- The fixed controls file is saved through a private kit call. A public save call in the kit needs BC's yes.

## Review notes from 0.7.0 (G7.14 and the gate, small things for BC to pick)

- The working tagline "Dig down, sell up, dig deeper." and the hook wait for BC's pick.
- With Reduce motion on, the start screen holds in the clay, so the town never shows. Holding at the grass is a one-line change.
- Held upright on a tall phone, the start screen houses draw at about half size.
- On an old hill whose grass was dug, a house can stand right next to another or over the start column.
- The keepers' lines are saved per hill. Old 0.7.0 test saves start with none heard.
- In the headless test browser the game runs at about 4 frames a second, so held-button browser tests hold until the game reacts, not for a fixed time.
- The Gemini style block in CLAUDE.md still says "a town living in rooms dug into it". Only BC changes it.
- STANDARDS_OVERRIDES.md still lists the Room guide assist. Only BC changes it.
- The old 0.6.0 review notes about rooms, carts and the ridge no longer apply.

## Review notes from 0.6.0 (G7.14 and the gate, small things for BC to pick)

- Prices rise only a little along each line: picks 80 and 82, lamps 300 and 360, boots 110 and 140. The pace check set them on three hills. Tune after BC plays.
- On some hills outside the pace check's three, a buy lands a few seconds outside its window (seed 2026 sack_12 at 2.09 and pick_2 at 4.40, seed 99 lamp_1 at 6.83).
- The pace bot carves its later rooms at fixed columns 24, 28, 32 and 36.
- The bigger lamp scans more cells for lumps each frame (15 by 15 at radius 6 against 11 by 11). Check the frame rate on a phone.
- On a ridge full of shafts a cart can stand up to 3 cells from its owner, or be left off.
- A mirrored cart flips only its handles and back leg. The load on it stays as drawn.
- The R4 review case in `dig_check.gd` now runs with six cards on the ridge, not the real three.
- The laced boots let the digger hop out of a room 2 tall without a wall. Kept as a calm win.

## Later

- A sideways hill: dig into a cliff face, not down.
- The other assists (G4.12): Soft ground and Slow slide.

## Not planned (they break the pillars)

- Foes, bosses, health and loss on death (G4.1, pillar 3).
- A lamp or air that runs out (pillar 3 and Home by Dusk's energy bar).
- A hookshot or jetpack (the reference and Home by Dusk's hook).
- Bombs, dynamite and the drill (the reference).
- Bought teleporters and tool cogs (the reference).
- Steam robots, a western town or a gold rush (the reference and Sundown Row).
- An ancient machine or lost race at the bottom (the reference).
- Furniture, rent, needs bars and feeding (chores).
- Room and home building, families and move-ins (BC, 2026-12-18).
- Purchases, ads and wait timers (G6.13).

## Decisions from BC

- 2026-11-16: N3 on the ideas list, a dig down and sell game, with no enemies and no fall damage.
- 2026-12-16: "lets build a new game from out github backlog like [a dig down and sell game and its sequel]. take time to define the gameplay, features, and way to seperate it from the original game". N3 picked to plan.
- 2026-12-16, night: "A Make Room". The core is picked.
- 2026-12-16, night: "Yes, build it". The look and sound page went live: https://bclark10121-cloud.github.io/bc-decisions/2026-12-16-n3-look-and-sound/
- 2026-12-16, night: the look and sound picks. Pick in the ground icon, the blue work jacket digger, one digger, a chalk hill, Down the shaft, dusk blue and ember, Coustard, clean toy render, The town on the shaft, Fireflies and Stardust, Pleasant Porridge, Clay and wood, Free rope, Push to dig, "Dig a room the right size and someone moves in.", Make Room, Below the water table next.
- 2026-12-16, night: "Yes, start 0.1". Brief approved. The game starts.
- 2026-12-16, night: "in the next release, we need a higher resolution and better animated main chararacter and then start adding background images for rocks and ground". Then "After 0.1 ships". 0.1 ships with the drawn toy look. 0.2 is the new digger, 0.3 the rock and ground pictures. The ridge moves to 0.4.
- 2026-12-17: "Start 0.2". 0.2 The digger starts.
- 2026-12-17: "Calmer walk first". 0.2.1 The calmer walk comes before 0.3: about 4 strides a second, a little foot slide.
- 2026-12-17: "lets work on make room game next release". 0.3 The ground starts: painted topsoil, clay, chalk, gravel, stone and lumps.
- 2026-12-17: "Start 0.4". 0.4 The ridge starts: three cards, the next door rule, two families and gifts.
- 2026-12-17: "I dont like the gameplay loop. i want it closer to [that dig game]". Picked "Sell and upgrade" from four parts of that loop (not the dimming lamp, the caves or danger). The calm pillars stay. Pillar 1 becomes "Dig deeper, sell, upgrade, dig deeper". Shopkeepers open shops in rooms you dig. Nell's lot and Ada's lot stay as homes.
- 2026-12-17: "Yes, start 0.5". 0.5 Sell and upgrade starts. A new tagline waits for BC's pick.
- 2026-12-18: "finish 0.5 review and release". 0.5.0 ships.
- 2026-12-18: "Start 0.6". 0.6 Lamp and boots starts and ships.
- 2026-12-18: "Start 0.7", then "lets pause this relase until i more tokens". The lift paused mid-build.
- 2026-12-18: "remove any of the build a room gameplay and text from NPCs ... remove the idea of the building a home gameplay". Picked "Surface town, calm". Shopkeepers sell from little houses on the grass. You only dig, sell and upgrade. Nell's lot and Ada's lot go. No foes, no fall damage and the lamp never runs out. The lift is dropped.
- 2026-12-19: "continue", then 0.7.0 The town ships. Shelf picture: "Keep 1 The town" (the four houses on the grass).
- 2026-12-19: "i keep getting stuck, I also need to be able to dig up on a rock. maybe also allow the user to jump better off another rock or wall." 0.7.1 Dig up: dig up, a higher start jump and kick, kicks off a lone rock.
