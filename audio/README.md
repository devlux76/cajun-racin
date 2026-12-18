# Audio drop-in folder

Put recordings here with exactly these names and the game picks them up; until then each
line shows as a caption only, and the synthesized zydeco band plays.

- `music/level-1.mp3`: looping soundtrack for the bayou level (add `level-2.mp3`… and
  extend `MUSIC` in `src/bayou/voice.ts` for more levels)
- `voice/*.mp3`: one file per line; the names and texts are listed in `LINES` in
  `src/bayou/voice.ts` (e.g. `voice/start-allons.mp3` = "Allons, allons! Crank that motor!")

Voice lines duck the music automatically. Any format the browser decodes works if you
change the extension in `voice.ts`.
