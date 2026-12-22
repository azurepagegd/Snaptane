# Snaptane

A [GDPatch](#requirements) mod for **SNAPTIC** that ports the Octane from Rocket League: press a key and drive it.

## Features

- Turn into the Octane and back with one key
- Car physics ported from [RocketSim](https://github.com/ZealanL/RocketSim): boost, jump, flips, powerslide, air roll
- Boost flame and trail, top speed wheel streaks, and sounds
- Keyboard, mouse and controller support with rebindable controls
- Multiplayer: see other Snaptane players as Octanes

## Requirements

- SNAPTIC with GDPatch
- Optional: SnapticBase for the in-game settings page
- Optional: SnapticMultiplayer to play with others

## Install

1. Create the folder `<SNAPTIC folder>\GDPatch\mods\car_morph\`
2. Extract the mod into it, so `gdpatch_mod.toml` is directly inside `car_morph`
3. Start the game, load a level and press **V**

To update, delete the `car_morph` folder, download the new .zip file, and extract it to the mods folder. (`<SNAPTIC folder>\GDPatch\mods\car_morph\`)

## Controls

| Action | Keyboard | Controller (Xbox / PlayStation) |
| --- | --- | --- |
| Turn into car / back | V | D-pad up |
| Throttle / brake | W / S | RT / R2, LT / L2 |
| Steer | A / D | Left stick |
| Nose down / up | W / S | Left stick up / down |
| Jump / flip | Space | A / Cross |
| Boost | Shift | B / Circle |
| Powerslide | Ctrl | X / Square |
| Free air roll (hold) | C | LB / L1 |
| Air roll left | Q | Y / Triangle |
| Air roll right | E | RB / R1 |

Controls can be changed in the settings. While you drive, the normal player controls are turned off.

## Multiplayer

With SnapticMultiplayer, players who also have Snaptane see each other as Octanes.

- Players without Snaptane see the normal character.
- Other players' car sounds are not played.

## Troubleshooting

Check `<SNAPTIC folder>\GDPatch\output.log` for lines starting with `[car_morph]`.

## Credits

- Made by **notazurerl**
- Physics ported from [RocketSim](https://github.com/ZealanL/RocketSim) by ZealanL, MIT License (see `RocketSim-LICENSE.txt`)

Snaptane is a fan project, not affiliated with or endorsed by Psyonix or Epic Games. Rocket League and the Octane belong to their owners.
