# SELFTEST — Granite & Ice

Environment: Node v24.22.1. No headless browser available
(no chromium/firefox/playwright), so no browser screenshots or real-device
touch test were possible here.

## Checks run
- Extracted game script: `node --check` — syntax OK.
- External URLs in game/index.html: 0 (fully offline).
- Logic harness (DOM/canvas stubbed, driving `window.__CURL_TEST__`):
  **18 pass / 0 fail**
  - match start (end 1, AI throws first, player hammer), scores 0–0
  - draw-weight (41%) stone stops in/near house
  - positive curl bends right, negative left
  - takeout collision moves target stone
  - short stone removed at hog line
  - scoring: 2 closest count, guard outside house ignored; blank end
  - full end completes; end score recorded
  - full match reaches game over with winner
  - restart resets; AI chooses takeout vs shot stone
  - sweeping makes stone run farther
  - 4 screenshot scenes draw (>200 draw ops each)
- `MAKEFUN_OUTPUT_DIR=out node main.ts` — writes out/game, out/screenshots,
  out/dossier.json; warns vendor kit file missing.

## Screenshots
`screenshots/{title,aim,sweep,house}.png` (1280×800) are renders of the
game's own drawing code: the game was run in Node with a recording canvas
stub via its `?shot=` scenes, and the recorded draw operations were
rasterised with PIL. They show the sheet from above, house, both teams'
stones, brush trail, and end/hammer/score HUD as the brief requires.
Caveat: gradients are approximated by their final stop and DOM controls are
not in frame, so a real Chrome screenshot will look richer. Re-shoot in a
desktop browser before submitting if possible.

## Known limitations
- `vendor/makefun-game.ts` not included (kit not available here) — Rick to
  copy unchanged from the kit; `main.ts` flags its absence.
- No browser play-test: visual polish, frame rate, audio feel and touch
  behaviour unverified on a real device.
- Simplified rules: no free-guard-zone protection; hog/back/side removal
  simplified (documented in-game).
