# Sunpatch Garden

[![make.fun](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200)
[![Rank](https://make.fun/badge/best-gardening-game-20261201-2200/LFYYYDSNB/sunpatch-garden/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200)
[![Reward](https://make.fun/badge/best-gardening-game-20261201-2200/LFYYYDSNB/sunpatch-garden/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200)

A complete original gardening game in plain HTML5 canvas + JavaScript, built for the
[make.fun bounty "Make the best gardening game"](https://make.fun/bounty/best-gardening-game-20261201-2200).
No libraries, no network, no build step — just static files that open in a desktop browser.

## How to play

Run `node serve.ts` and open http://localhost:8080, or serve `game/` with any static
HTTP server and open `index.html`.

- **Plant**: pick a seed (keys 1–4, or click the toolbelt), click a bed.
- **Water**: pick the watering can (key 5), click a bed. Rainy days water every bed for free.
  Refill at the old well (key R, or click the well).
- **Harvest**: pick the glove (key 6), click a ripe crop (★). Ripe crops wilt after 2 days —
  clear them with the shovel (key 7).
- **Sell**: press S (or click Sell) to sell the whole harvest basket.
- **End the day**: Space (or click End Day). Crops grow overnight when the soil is moist.
- **Goal**: earn 500 coins to become Garden Master.

## The garden

- **4 crops**, each with its own look, growth time, price and season: Sproutleaf (2d, loves
  spring), Sun Tomato (4d, doubles in summer), Gold Pumpkin (7d, best in autumn),
  Moon Berry (5d, spring & autumn only, sleeps in summer and winter).
- **4 seasons of 10 days** (Spring / Summer / Autumn / Winter) with a season calendar in
  the top bar, plus Sunny / Rainy / Cloudy weather that changes what the day does.
- **24 beds** showing every growth stage — seeds, sprouts, young plants, ripe crops —
  plus moisture drops, wilted beds and a gardener who carries the selected tool.
- **Seed shop, harvest basket, water tank and goal progress** are always on screen.
- Synthesised WebAudio sounds (plant, water, harvest, coins, birdsong) — no audio files.
  M mutes, P pauses.

## Files

- `game/index.html` — the page; `game/src/main.js` — boot + game loop.
- `game/src/config.js` — crops, seasons, weather, tuning (all numbers in one place).
- `game/src/random.js` — seeded RNG (deterministic screenshot scenes).
- `game/src/world.js` — pure game state: planting, watering, growth, harvest, selling.
- `game/src/render.js` — all canvas drawing: beds, crops, gardener, HUD, panels.
- `game/src/input.js` — mouse + keyboard controls.
- `game/src/audio.js` — WebAudio bleeps and chirps.
- `game/src/shots.js` — `?shot=cover|spring|harvest|autumn&seed=N` staged scenes used
  for the screenshots (paints twice, sets `window.__shotReady`).
- `main.ts` — the make.fun hand-in: copies `game/` + `screenshots/` to the output
  directory and writes `dossier.json` via `vendor/makefun-game.ts`.
- `serve.ts` — local dev server (`node serve.ts`, http://localhost:8080).

## Screenshots

`1-cover.png` (Summer, day 4 — beds at every stage, watering can in hand),
`2-spring.png` (Spring, day 3 — first sprouts),
`3-harvest.png` (Summer, day 8 — ripe crops, full basket),
`4-autumn.png` (Autumn, day 5 — pumpkins at their best).
All four are real renders of this game's own code, 1280×800.

## License

MIT — see `LICENSE`.
