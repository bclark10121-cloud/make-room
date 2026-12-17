# Credits

Make Room is an original game. The hill, the rooms, the families and every rule are built in code for this game. The digger is a sprite sheet rendered from a toy model made for this game (below). No personal names here (G1.11).

## Music (found through the Patch.gg asset library)

- Start screen: "Fireflies and Stardust" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1600061).
  Licensed Creative Commons Attribution 4.0 International. https://creativecommons.org/licenses/by/4.0/
  Changes: converted from MP3 to Ogg Vorbis by Patch.gg, loudness set to -18 LUFS (G5.28).
- While you dig: "Pleasant Porridge" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN2100004).
  Licensed Creative Commons Attribution 4.0 International. https://creativecommons.org/licenses/by/4.0/
  Changes: converted from MP3 to Ogg Vorbis by Patch.gg, loudness set to -18 LUFS (G5.28).

## Fonts

- Title font: Coustard Black by The Coustard Project Authors. https://github.com/google/fonts/tree/main/ofl/coustard
  Licensed SIL Open Font License 1.1, in `fonts/OFL-Coustard.txt`.

## Made for this game

- The Clay and wood sound effects (`audio/click.wav`, `dig.wav`, `lump.wav`, `jump.wav`, `wall.wav`, `fits.wav`, `door.wav`, `puff.wav` and `coins.wav`), made in code from filtered noise and tones for BC's pick of 2026-12-16.
- `audio/blip.wav` and `audio/pick.wav` from the studio starter, made by `tools/make_starter_audio.py`.
- The digger (`art/digger.png`, `art/sack.png` and `art/sack_full.png`), made for Make Room through Gemini (Nano Banana Pro, through `tools/nano_banana.py`) and Meshy (Image to 3D, licence Private, owned by the studio) from original reference art (G8.3, G8.4), 2026-12-17. Rendered to a sprite sheet in Blender with the scripts in `tools/digger/`.
- The painted ground (`art/ground/topsoil.png`, `clay.png`, `chalk.png`, `gravel.png` and `stone.png`) and the painted lumps (`art/ground/coal_1.png` to `coal_3.png` and `ironstone_1.png` to `ironstone_3.png`), made for Make Room through Gemini (Nano Banana Pro and Nano Banana 2.1, through `tools/nano_banana.py`) from original reference art (G8.3, G8.4), 2026-12-17. Made seamless and cut out by `tools/ground/make_ground.py`. The prompts are in `art_src/ground/README.md`.

## Tools

- Godot Engine 4.7.2. https://godotengine.org (MIT licence)
