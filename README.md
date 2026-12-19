# Jak 3 Chaos Mod

Imagine lining up a jump in Spargus just as chat votes for Moon Gravity.

Jak 3 Chaos Mod is an OpenGOAL project inspired by GTA Chaos Mod. The plan is to trigger a random effect every 30 seconds or let Twitch viewers vote on what happens next.

**Development status** — The current build plays Jak 3 without chaos effects. The effect system, Twitch voting, and HUD are planned.

## Run the development build

You need Windows x64, Git, and your own supported Jak 3 PS2 disc image. The tested US release is `SCUS-97330`. No disc image or extracted game data is included.

1. Follow the [setup guide](docs/SETUP.md) to check out the project, validate the disc, and build the game.
2. Run this command in PowerShell from the repository root. It keeps test saves separate from your usual OpenGOAL profile.

```powershell
./out/build/Release/bin/gk.exe -v --game jak3 --config-path "$PWD\out\phase0-profile" -- -boot -fakeiso
```

## Planned effects

| Effect | What happens |
| --- | --- |
| Moon Gravity | Jumps carry Jak higher and he falls more slowly. |
| Mirror Universe | Movement controls reverse for a short time. |
| YEET | Jak launches straight up. |
| Weapon Roulette | The game switches to another weapon Jak can use. |

The first milestone is offline play with a configurable timer and reversible effects. Later, viewers will vote once per round from a shortlist of compatible effects. The HUD will show the countdown, votes, and remaining time on active effects.

## Development

Start with the [Jak 3 gameplay code](goal_src/jak3/), [build definition](goal_src/jak3/game.gp), or [disc configuration](decompiler/config/jak3/). Some dependencies still live in folders named for earlier games. See the [build notes](docs/SETUP.md#shared-dependencies) before pruning them.

Based on [OG-Mod-Base](https://github.com/OpenGOAL-Mods/OG-Mod-Base) and [OpenGOAL](https://github.com/open-goal/jak-project). See the [license](LICENSE).
