# Snaptane

A [GDPatch](#requirements) mod for **SNAPTIC** that turns you into a car at the press of a key. Bring your own FBX model.

## Features

- Turn into your own car model and back with one key
- Car physics ported from [RocketSim](https://github.com/ZealanL/RocketSim): boost, jump, flips, powerslide, air roll
- Textures for the body, chassis and tires, with tire detection by shape
- Boost flame and trail, top speed wheel streaks, and sounds
- Keyboard, mouse and controller support with rebindable controls
- Multiplayer: see other Snaptane players as cars

## Requirements

- SNAPTIC with GDPatch
- A car model in `.fbx` format (not included)
- Optional: SnapticBase for the in-game settings page
- Optional: SnapticMultiplayer to play with others

## Install

1. Create the folder `<SNAPTIC folder>\GDPatch\mods\car_morph\`
2. Extract the mod into it, so `gdpatch_mod.toml` is directly inside `car_morph`
3. Put your `.fbx` file in `car_morph\models\`
4. Start the game, load a level and press **V**

To update, back up your `models` and custom sound files, delete the `car_morph` folder, install again, then put your files back.

## Textures

Put these in the `models` folder. `png`, `jpg`, `webp`, `tga` and `bmp` work, and the model needs UVs.

| File | Applies to |
| --- | --- |
| `car.png` | Main body and anything not listed below |
| `chassis.png` | Parts named `chassis` (falls back to `car.png`) |
| `tire.png` | Parts named `tire`, `tyre` or `wheel` |

Optional `_normal`, `_roughness` and `_metallic` maps are supported, for example `car_normal.png`. Glass, lights, rims and interior are left alone. If no part is named as a tire, the mod looks for the wheels by their shape.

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
| Rotate model 90° (while stopped) | Shift + V | |

Controls can be changed in the settings. While you drive, the normal player controls are turned off.

## Custom sounds

Replace any sound by adding an `.mp3` or `.ogg` with the same name to the `sounds` folder: `impact`, `boost`, `jump`, `doublejump`, `flip`, `land`, `drive`, `reverse`.

## Multiplayer

With SnapticMultiplayer, players who also have Snaptane see each other as cars.

- Each player sees cars using the model and textures in **their own** `models` folder. No files are sent between players.
- Players without Snaptane see the normal character.
- Other players' car sounds are not played.

## Troubleshooting

Check `<SNAPTIC folder>\GDPatch\output.log` for lines starting with `[car_morph]`.

## Credits

- Made by **notazurerl**
- Physics ported from [RocketSim](https://github.com/ZealanL/RocketSim) by ZealanL, MIT License (see `RocketSim-LICENSE.txt`)
