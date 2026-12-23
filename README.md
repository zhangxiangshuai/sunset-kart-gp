# Sunset Kart GP

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/zhangxiangshuai/sunset-kart-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/zhangxiangshuai/sunset-kart-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A pseudo-3D kart racer in a single static HTML file (`game/index.html`), no
dependencies and no network requests. Built for the make.fun bounty
"Make the best kart racer game".

8-kart grid, 3 laps, 7 AI rivals with rubber-banding, drift mini-turbos,
item boxes (rocket boost, star, homing shell, banana), boost pads, coins,
full HUD (position, lap, timer, item slot, speedometer, progress bar),
title screen, countdown, results board, pause/mute, and WebAudio-synthesised
engine and effects. All art is drawn procedurally on canvas.

## Play

Open `game/index.html` in a desktop browser, or serve locally:

    node serve.ts   # then open http://localhost:8080

Controls: Arrow keys / WASD to drive, Shift or Space to drift (release for
a mini-turbo), E / Ctrl to use an item, P pause, M mute, Enter start.

## Entry layout

- `game/index.html` — the game (single file)
- `main.ts` — Node 22 entry that copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json`
- `vendor/makefun-game.ts` — make.fun kit library, copied verbatim
- `screenshots/` — 1-start.jpg, 2-play.jpg, 3-end.jpg
- `LICENSE` — MIT

Run the entry locally:

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
