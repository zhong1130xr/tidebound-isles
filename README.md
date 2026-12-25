# Tidebound Isles ⚓

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zhong1130xr/tidebound-isles/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zhong1130xr/tidebound-isles/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open-world sailing adventure that runs offline in a desktop browser from static files. Built for the make.fun bounty **“Make the best open world game”**.

The Long Night scattered the **12 Dawn Shards** across an archipelago of eight named islands. You are **Pip**, the last tide-courier. Sail the open sea, gather every shard, dodge the storm wisps that hunt you, talk to the islanders, and relight the three shrines — the Shrine of First Light, the Shrine of Embers, and the Shrine of Gulls — before your hull gives out.

## How to play

Open `game/index.html` in Chrome (or any modern desktop browser). No network, no build step, no dependencies.

| Input | Action |
|---|---|
| WASD / arrow keys | Sail |
| Shift (hold) | Dash — wisps cannot hurt you while dashing, but it drains starlight |
| E | Talk to islanders / deliver shards at a shrine |
| M | Open / close the chart (map) |
| R | Restart |
| Touch | On-screen joystick + ACT / DASH buttons |

**Goal:** collect Dawn Shards (4 at a time), deliver them to each shrine with **E**, and light all three shrines to restore the dawn. Relighting a shrine repairs your hull. If the storm wisps sink you, the tide wins.

## What's in the world

- A 3400×2400 open sea with 8 named islands (Port Lumen, Palmrest, Emberfall, Frosthaven, Gullspire, Turtlecove, Mistral Cay, The Tooth) — layered meadows and highlands, harbours with docks and rowboats, two sweeping-beam lighthouses, chimney-smoke cottages, palms, pines, flower meadows, foam-ringed rocks, drifting cloud shadows and gulls
- Dawn light that grows as shrines relight, sun glints and deep-water patches on the sea, wake trails and dash spray behind your striped-sail boat
- Pip and 6 costumed islanders (harbour keeper, fisherman, shrine keeper, sea captain, lighthouse keeper, shell merchant) with faces, hats, animated arms and speech bubbles
- 3 side quests beside the main quest: deliver Marla's parcel to Finn, rescue swimmer Tam and carry him to Captain Brine, collect 8 shells to trade with Pell for hull repairs — tracked in the quest panel and marked on the chart
- 3 shrine landmarks, a dotted delivery route, minimap plus full chart (M), 9 storm wisps, synthesized chimes (N to mute), polished title and results screens

## Repository layout

- `game/index.html` — the whole game (single file, HTML + Canvas + JS)
- `screenshots/` — real renders of the game
- `main.ts` — Node 22 entry that copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`
- `LICENSE` — MIT

Run the entry point with Node 22.18+:

```bash
node main.ts
```

## License

MIT — see `LICENSE`.
