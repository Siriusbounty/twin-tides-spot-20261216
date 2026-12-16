# Twin Tides — Spot the Difference

[![make.fun competition](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/c/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Siriusbounty/twin-tides-spot-20261216/rank.svg)](https://make.fun/c/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Siriusbounty/twin-tides-spot-20261216/reward.svg)](https://make.fun/c/best-spot-the-difference-game-20261215-0400)

A complete spot-the-difference game that runs offline in a desktop browser
from static files — no images, no network requests, pure canvas 2D.

**Four hand-painted procedural scenes**, each drawn twice from the same
painter with nine deliberate differences hiding in the twin:

- 🪸 **Coral Reef** — clownfish, turtle, treasure chest, seahorse, jellyfish
- 🏔️ **Alpine Village** — crescent moon, clock tower, cable car, snowman
- 🌿 **Botanical Greenhouse** — sunflower, orchids, fountain, a sleeping cat
- ⚓ **Harbor at Dawn** — lighthouse beam, sailboats, hot-air balloon

## How to play

Open `game/index.html` in Chrome. Click a difference on **either** picture —
gold rings with green ticks mark what you found, and the HUD counts down how
many remain. Three hints per scene (teal ring), streak multiplier up to ×5,
miss penalty, timer with end-of-scene bonus, WebAudio chimes, and full
keyboard play (arrows + Enter crosshair, `H` hint, `1`–`4` scenes, `R` restart).

Deep links: `game/index.html?scene=2&found=3` opens mid-game.

## Entry layout

- `game/index.html` — the whole game (painters, logic, HUD, sound)
- `screenshots/` — four real renders of the game, one per scene
- `main.ts` — copies `game/` + `screenshots/` to `/output`, writes `dossier.json`
- `vendor/makefun-game.ts` — the kit library, unchanged

Built for the [make.fun](https://make.fun/c/best-spot-the-difference-game-20261215-0400)
"best spot the difference game" competition. MIT licensed.
