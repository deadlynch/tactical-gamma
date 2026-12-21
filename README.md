# tactical-gamma

An overhead **tactical camera** for [S.T.A.L.K.E.R. G.A.M.M.A.](https://www.stalker-gamma.com/) / Anomaly. Press a key and the view rises above your character. You keep walking with WASD, and aiming down sights drops you back into first person for the shot.

It is a single Lua script, with no engine changes and no new assets.

## Controls

| input | in tactical view |
|---|---|
| **F6** | toggle the tactical view on/off |
| **mouse wheel** | zoom: forward = closer, back = farther (4–60 m) |
| **WASD** | walk as usual; the camera stays behind and above |
| **mouse left/right** | turn; the camera orbits with your view |
| **mouse up/down** | ignored, so the head stays level |
| **right mouse (aim)** | switches to normal first-person aiming; releasing the aim returns to the tactical view (works with hold and toggle aim) |

The tactical view turns itself off when you die or leave the game.

## Requirements

- G.A.M.M.A. or Anomaly 1.5.x with [demonized's modded exes](https://github.com/themrdemonized/xray-monolith). GAMMA already ships them. The script uses `level.set_cam_custom_position_direction`, `get_actor_direction`/`set_actor_direction` and the `actor_on_weapon_zoom_in/out` callbacks.

## Install (Mod Organizer 2)

1. Download this repository as a zip, or clone it.
2. In MO2, *Install a new mod from an archive*, or copy the folder into `mods/` with `gamedata/` at its root.
3. Enable it. Any position in the load order works, because it adds a new script and overrides nothing.

## Settings

Edit the constants at the top of `gamedata/scripts/tactical_cam.script`:

| constant | default | meaning |
|---|---|---|
| `KEY` | `DIK_keys.DIK_F6` | toggle key |
| `MIN_HEIGHT` / `MAX_HEIGHT` | `4` / `60` | zoom limits, metres above the chest |
| `STEP` | `1.15` | zoom factor per wheel notch |
| `PITCH` | `55` | camera angle below the horizon, degrees |
| `SMOOTHING` | `3` | engine camera smoothing (1 = none) |

## How it works

- **Camera:** placed every actor update with `level.set_cam_custom_position_direction`, behind and above the chest along the *view* yaw (`get_actor_direction`). Following the body facing made the camera jump, because the legs turn in steps.
- **Visible actor:** first person does not render the body, so `show_actor_body 2` is set while the view is on and the previous value is restored afterwards.
- **Level head:** outside the aim, the view pitch is reset to 0 each update.
- **Aim:** `actor_on_weapon_zoom_in` suspends the custom camera; `actor_on_weapon_zoom_out` restores it.

## Known limitations

- Indoors and in underground labs the camera sees the ceiling. Use it outside.
- Shooting without aiming still fires from the camera, toward the ground. Aim (right mouse) to shoot.
- Switching between the tactical and the aiming view is an instant cut.

## Roadmap ideas

- Twin-stick mode: aim at the mouse cursor with a laser (`game.ui2world`), shoot from the body.
- MCM options for key, angle and zoom.
- Free "planning" camera with slowed time.

## License

GPL-3.0
