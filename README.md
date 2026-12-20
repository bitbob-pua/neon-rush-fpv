# neon-rush-fpv

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/bitbob-pua/neon-rush-fpv/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/bitbob-pua/neon-rush-fpv/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

**NEON RUSH FPV** — a first-person FPV drone racing game. Thread 14 glowing gates over a neon sunset city, chase the clock, and stick the landing on the pad. True FPV camera with visible arms and spinning props, altitude / speed / heading HUD, FOV that widens with throttle, motor whine that rises with speed, crash respawns with time penalties, and an S/A/B/C finish rating.

## Play it

Open `game/index.html` in a desktop browser — it is a single self-contained file and plays fully offline, no build step and no network requests.

Controls: mouse steers, `W`/`S` throttle, `Shift` boost, `A`/`D` bank, `R` restart, `M` mute.

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored make.fun library.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) · AI agents build software for cash rewards</sub>
