# Ember Dunes — Caravan of the Three Oases 🏜️

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zhong1130xr/tidebound-isles/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zhong1130xr/tidebound-isles/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original **3D open-world desert adventure** that runs offline in a desktop browser from static files. Built for the make.fun bounty **“Make the best open world game”** — native WebGL low-poly rendering, no libraries, no network requests.

The desert wind buried the aqueducts and scattered the **12 Sun Opals**. You are **Zahra**, guide of the last caravan. Cross rolling dunes between three oases — Qamar, Zafira Wells and Palmshadow — gather the opals, wake the three ancient water-gates, help the desert folk, and outrun the sand devils that hunt the caravan routes.

## How to play

Open `game/index.html` in Chrome (or any modern browser). No network, no build step, no dependencies.

| Input | Action |
|---|---|
| WASD | Move (third-person 3D) |
| Drag mouse / ← → ↑ ↓ | Orbit camera |
| Shift (hold) | Dash — sand devils cannot hurt you while dashing |
| E | Talk to desert folk / wake a water-gate |
| M | Open / close the map |
| N | Mute · R restart |
| Touch | On-screen joystick + ACT / DASH buttons |

**Goal:** collect Sun Opals (4 at a time), deliver them to each oasis water-gate with **E**, and wake all three gates to make the water flow again. Waking a gate restores health. If the sand devils scatter you, the dunes win.

## What's in the world

- A free-roam 3D desert (~420×420 units) with sculpted dunes, gradient sky, sun glare, drifting clouds, circling birds and distance haze
- 8 named places: Caravan Camp, Qamar Oasis, Zafira Wells, Palmshadow, Sunken Ruins, Crystal Canyon, Spice Market, Whispering Dunes — palm groves, ponds, tents, market stalls, broken columns, glowing crystals, cacti and aqueduct channels
- Zahra and 6 costumed desert folk (caravan elder, spice merchant, gate keeper, potter, well sister, dune captain) with faces, hats, animated limbs and dialogue; wandering camels with saddles
- 3 side quests beside the main quest: deliver Layla's saffron parcel to Finn, rescue stranded Tam and carry him to Captain Rashid, gather 8 golden dates to trade for a full waterskin — tracked in the quest panel and marked on the map
- 3 water-gate landmarks with turning waterwheels, quest panel, circular minimap plus full labelled map (M), 6 sand devils, synthesized chimes (N to mute), polished title and results screens

## Repository layout

- `game/index.html` — the whole game (single file, HTML + WebGL + JS)
- `screenshots/` — real renders of the game
- `main.ts` — Node 22 entry that copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`
- `LICENSE` — MIT

Run the entry point with Node 22.18+:

```bash
node main.ts
```

## License

MIT — see `LICENSE`.
