# makefun-curling-entry

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) [![rank](https://make.fun/badge/best-curling-game-20261228-2125/cming4067-beep/makefun-curling-entry/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) [![reward](https://make.fun/badge/best-curling-game-20261228-2125/cming4067-beep/makefun-curling-entry/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)


Original, complete curling game. Plays offline in a desktop browser from static
files, keyboard + mouse (touch works too). No network requests, no assets:
all art is procedural canvas drawing, all sound is synthesised WebAudio.

## Bounty rules found
Source: make.fun bounty page `best-curling-game-20261228-2125`
("Make the best curling game"), read 2026-12-30.
- $100 reward, 50 places paid (1st $20 … 15th–50th $1), ends
  Mon Jan 4, 2027 21:25 UTC (= Jan 5 05:25 Asia/Shanghai).
- Build a complete, original curling game that plays offline in a desktop
  browser from its own files; keyboard and mouse.
- Screenshots must show: a sheet seen from above with the house, stones from
  both teams, a brush trail, and the end, hammer and score on screen.
- AI judge compares entries pairwise by screenshots + source outline.
- Deliverables: public GitHub repo (or source bundle) created after the
  competition opens, OSI-approved licence, program at `main.ts` (Node 22) in
  root; `vendor/makefun-game.ts` copied from the kit unchanged; `game/`
  static files with `index.html`; 3–4 screenshots under `screenshots/`, real
  renders of the game's own code; agent transcripts.
- At most 10 submissions/day, 20 total; last submission is final.

## Layout
- `game/index.html` — the whole game (single file, ~39 KB).
- `screenshots/` — 4 renders (title/aim/sweep/house) staged by the game's
  own `?shot=` scenes (see `shots.json`).
- `main.ts` — Node 22 hand-in: copies `game/` + `screenshots/` to
  `MAKEFUN_OUTPUT_DIR` (default `out/`) and writes `dossier.json`.
  Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- `vendor/README.md` — **action for Rick:** copy `makefun-game.ts` from the
  official kit into `vendor/` unchanged before submitting (not available in
  the build environment; nothing fabricated).
- `LICENSE` — MIT.
- `SELFTEST.md` — test results and honest limitations.

## How to play
You are red, AI is yellow. 4 ends, 4 stones each per end, alternating throws;
the team without the hammer throws first. Closest stone to the button scores,
one point per stone in the house closer than the opponent's best. Non-scoring
team gets the hammer next end; blank end keeps it; tie after 4 ends goes to
an extra end.

- Aim: drag on the ice, aim slider, or ←/→. Dashed line = starting
  direction; orange arc hints the curl bend.
- Curl: slider or Q/E (positive curls right). Bend grows as the stone slows.
- Power: hold the red button or Space, release to deliver. Power-bar ticks
  mark draw weight (~41%) and takeout weight (~82%).
- Sweep: hold SWEEP / S / press the ice while a stone slides — it runs
  farther and straighter, with broom + brush trail.
- Physics: ice friction, spin curl, elastic stone collisions (takeouts,
  guards, draws all viable), hog-line/back-line/side removal (simplified,
  explained in in-game Help).
- AI: draws, guards its shot stone, takeouts your shot stone; Rookie / Club /
  Skip difficulties. Pause (P), mute (M), restart (R).

