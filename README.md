# Sunbeam Reel — 3 spots, 12 fish, tension reel, catch log, dock shop, SUN KOI

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/sis-bounty/sunbeam-reel/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/sis-bounty/sunbeam-reel/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A bright little fishing festival for the browser. Cast from the Sunny Pier,
hook the bite, and feather the tension meter while the fish surges — every
catch is counted in your log with its weight and coin value. Spend the day's
worth at the dock shop on rod, lure, line and bait upgrades, unlock the
Coral Reef and the Moonlit Deep, and chase the legendary SUN KOI. Reach
650 coins in 3 days, or land the koi, to win the festival.

- 12 original fish across 3 spots, each with its own colours, size, value
  and fight — from Bubble Perch to the 500-coin SUN KOI
- Charge-and-release casting across 3 depth zones (shallow, mid-water,
  deep — deep casts draw rarer fish worth 15% more), a bite-timing hook,
  and a hold/release tension-reel duel against surging fish (snap the
  line in the red zone and it is gone)
- A counted catch log (fish, kilograms, coins, species collected x/12,
  today's worth) and a dock shop with 4 upgrade tracks and 2 unlockable
  fishing spots
- 3 days × 8 casts, a festival goal bar, synthesized sound, keyboard +
  mouse, seeded runs (`?seed=N`), fully offline static files

## How to play

- Hold SPACE or the mouse to charge your cast, release to throw the bobber.
- When the yellow **!** pops, press SPACE / click instantly to hook.
- Hold to reel; ease off when tension runs into the red or the fish surges.
- Keys: 1–3 switch/unlock spots, L catch log, S dock shop, M mute.
  In the shop, 1–4 buy upgrades and ENTER starts the next day.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080. Static files, no build step, no network
requests. `node main.ts` hands the game in (copies `game/` and
`screenshots/` to `/output` with a dossier).

---

<sub>Entered on [make.fun](https://make.fun/?ref=0f4sc5cq&utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>

MIT licensed; see LICENSE.
