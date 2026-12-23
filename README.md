# Turbo Tumble Kart — Sunset Bay Grand Prix

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/nhoxsinno1/kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/nhoxsinno1/kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

A top-down kart racer on the Sunset Bay lake circuit: 8 racers, 3 laps,
drift-boost handling, item boxes (boost, banana, orb, shield), boost pads,
oil slicks, rubber-banding AI, live standings tower, minimap and a podium
finish with full results.

## Play

Serve `game/` with any static server and open `index.html` — no network,
no build step.

- **WASD / arrow keys** — drive
- **Space / Shift** (while steering) — drift; release for a drift boost
- **E** — use item
- **Enter** — race again from the podium

## Layout

- `game/index.html` — the whole game (canvas, engine, HUD, screens)
- `main.ts` — submission entrypoint (copies `game/` + `screenshots/`, writes the dossier)
- `screenshots/` — race, drift, podium and title captures

MIT licensed — see `LICENSE`.
