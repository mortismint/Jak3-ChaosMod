# Jak 3 Chaos Mod

A work-in-progress [OpenGOAL](https://github.com/open-goal/jak-project) mod inspired by GTA Chaos Mod. The idea is simple. Every 30 seconds, the game picks an effect or lets Twitch chat decide what happens next.

**Current status — playable baseline.** The opening Spargus arena has been tested on Windows. The game still plays normally. Chaos effects, voting, and the HUD are planned.

## Try the baseline

Follow the [Windows setup guide](docs/SETUP.md) to validate your own NTSC-U Jak 3 disc image, build the game, and launch with a separate save profile. The tested disc serial is `SCUS-97330`. Game data is not included.

## Planned gameplay

- **Random effects** — Play offline with a configurable timer. Moon Gravity would lower gravity for a short time. YEET would launch Jak straight up.
- **Twitch voting** — Choose from three or four eligible effects each round, with one active vote per viewer.
- **In-game HUD** — See the countdown, vote totals, and time remaining on active effects.

The first development milestone is a small set of reversible effects. They should pause during loading and cutscenes, respect mission restrictions, and restore normal gameplay when disabled.

## Repository guide

| Path | Purpose |
| --- | --- |
| [docs/SETUP.md](docs/SETUP.md) | Build commands, launch options, and test results |
| [goal_src/jak3](goal_src/jak3/) | Jak 3 gameplay code |
| [goal_src/jak3/game.gp](goal_src/jak3/game.gp) | Jak 3 build definition |
| [decompiler/config/jak3](decompiler/config/jak3/) | Disc extraction and decompiler settings |

## Credits

Built on [OG-Mod-Base](https://github.com/OpenGOAL-Mods/OG-Mod-Base) and [OpenGOAL](https://github.com/open-goal/jak-project). The shared engine, compiler, and tools are included so developers can build the game from source. See the [ISC license](LICENSE).
