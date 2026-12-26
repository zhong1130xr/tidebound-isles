# Ember Dunes — Caravan of the Three Oases 🏜️

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zhong1130xr/tidebound-isles/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zhong1130xr/tidebound-isles/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open-world desert adventure that runs offline in a browser from static files. Built for the make.fun bounty “Make the best open world game” — a single HTML file using **Canvas 2D** with a pseudo-3D, depth-scaled picture-book rendering style. No libraries, no build step, no network requests.

The desert wells have fallen silent. You are **Zahra**, guide of the last caravan. Cross the dunes between three oases — Qamar, Zafira Wells and Palmshadow — gather the **12 Sun Opals**, wake the three water gates (4 opals each), help the desert folk, and dash through the sand devils that roam the open flats.

## How to play

Open `game/index.html` in Chrome (or any modern browser). Progress auto-saves in the browser; the title screen offers **Continue the crossing** when a save exists, plus a confirmed **New game** entry that erases it.

| Input | Action |
|---|---|
| WASD / arrow keys | Walk |
| Shift | Dash (brief invulnerability, cooldown shown top-right) |
| E | Talk to desert folk / wake a water gate |
| M | Open / close the caravan atlas (map) |
| Touch | Joystick (left) + Map / Talk / Dash buttons (right), multi-touch |

**Goal:** collect Sun Opals, deliver 4 at a time to each oasis water gate with **E**, and wake all three gates to make the water flow again. Sand devils damage you on contact — dash through them or go around. After the ending, **Keep exploring** lets you roam the restored desert.

## What's in the world

- A free-roam desert (3600×2950 world units) with depth-scaled dunes, gradient sky, mesas, palms, tents, market stalls, ruins and crystals
- 8 named places: Caravan Camp, Qamar Oasis, Zafira Wells, Palmshadow, Spice Market, Sunken Ruins, Crystal Canyon, Whispering Dunes
- Zahra and 6 desert folk with dialogue; camels with double humps at camp and market
- 3 side quests: deliver dates to Layla, find Karim's lost scarf, hear the canyon song for Tariq
- 3 water-gate landmarks with waterwheels, quest HUD, full labelled atlas (M) with legend and progress, 3 roaming sand devils with a three-layer storm effect (far sand wall, soft dust, near trailing grains)
- Local save (position, health, opals, gates, side quests, cleared state) that restores on reload; screenshot/self-test modes never overwrite it

## Repository layout

- `game/index.html` — the whole game (single file, HTML + Canvas 2D + JS)
- `screenshots/` — real renders of the game
- `main.ts` — Node 22 entry that copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`
- `LICENSE` — MIT

Run the entry point with Node 22.18+:

```bash
node main.ts
```

## License

MIT — see `LICENSE`.
