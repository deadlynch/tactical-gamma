# tactical-gamma

An overhead **tactical camera** for [S.T.A.L.K.E.R. G.A.M.M.A.](https://www.stalker-gamma.com/) / Anomaly. Press a key and the view rises above your character. You keep walking with WASD, and aiming down sights drops you back into first person for the shot.

It is a single Lua script, with no engine changes and no new assets.

## Controls

| input | in tactical view |
|---|---|
| **F6** | toggle the tactical view on/off |
| **mouse wheel** | zoom: forward = closer, back = farther (orbit distance 3–70 m) |
| **WASD** | walk as usual; the camera stays behind and above |
| **mouse left/right** | turn; the camera orbits with your view |
| **mouse up/down** | orbits the camera vertically: back = down behind your character (3°), forward = almost straight down (85°) |
| **use key (F)** | acts on the nearest target within 2.5 m (marked `[F]`): picks up a loose item, loots a stalker or mutant corpse, opens a box, or talks to a stalker |
| **middle mouse** | pings the enemy under the screen centre (also while aiming or looking through binoculars) |
| *(screen centre)* | an invisible crosshair: your character's head and weapon follow whatever is at the centre of the screen |
| **right mouse (aim)** | switches to normal first-person aiming; releasing the aim returns to the tactical view (works with hold and toggle aim) |

The tactical view turns itself off when you die or leave the game.

### First person when it matters

The tactical view steps aside and returns by itself when:

- you **aim** (right mouse);
- map geometry **hides your character** from the camera (see below);
- your **hands are busy**: reloading (any weapon type), or an FDDA Redone action such as eating, drinking, bandaging, backpack, headgear, skinning or item pickup;
- you **talk** to someone: your character turns to the NPC, the dialog opens in first person, and the tactical view returns when it ends.

### Enemy ping

Point the screen centre at an enemy and press the **middle mouse** button. It works in the tactical view and while aiming or using binoculars, in any mode (*experimental*).

- `v Name  34 m` appears over the target: red for hostile stalkers, orange for mutants.
- Only enemies **your character can see** can be pinged (`db.actor:see`), so there is no marking through walls.
- The mark follows the target while you see it, then stays at the last known position. It lasts 30 s and fades over the last 10 s. Up to 8 marks, oldest dropped first.
- While the tactical view is on, or while aiming, the middle mouse pings instead of the G.A.M.M.A. Close Quarter Combat quick melee. Elsewhere quick melee works as usual.

### Buildings and tunnels

When map geometry hides your character from the camera (a roof, a floor above, a tunnel, a tall wall), the view drops to first person on its own. It returns to the tactical view once the camera can see you again. Short delays (0.3 s to enter, 0.7 s to leave) keep it from flickering in doorways and under awnings.

### Loot labels

Within 5 m, loose items (light yellow), stalker and mutant corpses (pale red) and friendly or neutral stalkers you can talk to (light green) get a floating name label that fades with distance. The nearest one within reach turns white with the use key in front: `[F] Knife`.

Boxes and stashes get a label only as the `[F]` target, so they stay discreet. An unknown stash is empty until you get its tip, so this gives nothing away. Mutant corpses and boxes are *experimental*. Thrown bolts are skipped.

## Requirements

- G.A.M.M.A. or Anomaly 1.5.x with [demonized's modded exes](https://github.com/themrdemonized/xray-monolith). GAMMA already ships them. The script uses `level.set_cam_custom_position_direction`, `get_actor_direction`/`set_actor_direction` and the `actor_on_weapon_zoom_in/out` callbacks.

## Install (Mod Organizer 2)

1. Download this repository as a zip, or clone it.
2. In MO2, *Install a new mod from an archive*, or copy the folder into `mods/` with `gamedata/` at its root.
   If you add or update files while the game is running, restart the game: MO2 only exposes new files to a freshly started game.
3. Enable it. Any position in the load order works, because it adds a new script and overrides nothing.

## Settings

Edit the constants at the top of `gamedata/scripts/tactical_cam.script`:

| constant | default | meaning |
|---|---|---|
| `KEY` | `DIK_keys.DIK_F6` | toggle key |
| `MIN_DIST` / `MAX_DIST` | `3` / `70` | zoom limits: orbit distance from the chest, metres |
| `STEP` | `1.15` | zoom factor per wheel notch |
| `PITCH` | `55` | starting orbit angle above the horizon, degrees |
| `MIN_PITCH` / `MAX_PITCH` | `3` / `85` | orbit angle limits |
| `PITCH_SENS` | `1.0` | orbit degrees per degree of mouse look |
| `PIVOT_UP` | `0.8` | the camera orbits a point this far above the chest, so the screen centre passes over the head |
| `AIM_DOWN` / `AIM_UP` | `60` / `40` | head/weapon pitch limits in the tactical view, degrees |
| `SMOOTHING` | `3` | engine camera smoothing (1 = none) |
| `LOOT_RADIUS` | `5` | metres around the actor that get loot labels |
| `MAX_LABELS` | `24` | labels shown at most, nearest first |
| `USE_RANGE` | `2.5` | metres: the use key takes loot this close |
| `COVER_CHECK_MS` | `100` | how often the camera's line of sight is tested |
| `COVER_ENTER_MS` / `COVER_LEAVE_MS` | `300` / `700` | blocked / clear this long before switching |
| `PING_KEY` | `DIK_keys.MOUSE_3` | ping key |
| `PING_RANGE` | `150` | metres |
| `PING_ANGLE` | `0.08` | share of the field of view around the centre that still counts |
| `PING_MS` / `PING_FADE_MS` | `30000` / `10000` | mark lifetime / fade-out |
| `ANIM_LEAVE_MS` | `400` | back to tactical this long after a hand animation |
| `ANIM_LOG` | `false` | log HUD animation names and busy/free switches, for debugging |

## How it works

- **Camera:** placed every actor update with `level.set_cam_custom_position_direction`, behind and above the chest along the *view* yaw (`get_actor_direction`). Following the body facing made the camera jump, because the legs turn in steps.
- **Visible actor:** first person does not render the body, so `show_actor_body 2` is set while the view is on and the previous value is restored afterwards.
- **Orbit:** the camera orbits a pivot above the chest at the wheel distance, behind the view yaw. Each update reads the view pitch the mouse added since the last frame and moves the orbit angle by that much instead.
- **Invisible crosshair:** the camera ray through the pivot is followed (`ray_pick`, ignoring the actor) to what it hits; the actor's view pitch is then set to look at that point from the head. Aiming down sights therefore starts on the same target, third-person style.
- **Aim:** `actor_on_weapon_zoom_in` suspends the custom camera; `actor_on_weapon_zoom_out` restores it.
- **Buildings:** a `ray_pick` limited to static geometry (`rq_target.rqtStatic`) runs from the chest to the camera position; NPCs, items and the actor never block it. "Covered" suspends the tactical view the same way aiming does.
- **Labels:** `level.iterate_nearest` scans every 300 ms; positions are projected each frame with `game.world2ui` onto a HUD window (`configs/ui/tactical_cam.xml`). If that file is not visible (for example, it was added while the game was running), labels turn off instead of crashing.
- **Use key:** the engine's use ray starts at the camera, which looks at the actor, so it never hits loot. The script takes items with `db.actor:take_item`, opens stalker corpses with `ui_inventory.start("loot", corpse)` and boxes and mutant corpses with `obj:use(db.actor)`. For dialogs, calling `use()` or `run_talk_dialog` by hand opened the loot screen or nothing, so the script turns your character to the NPC's head, switches to first person and presses the real use key (`level.press_action`) three frames later; the engine then follows its normal path.
- **Busy hands:** polled every frame, since animation names differ per weapon and FDDA's motions fire no HUD animation callback: the active weapon in reload state (`get_state() == 7`) or FDDA Redone's action queue running (`lam2.is_running()`, looked up once and skipped when the mod is absent).
- **Ping:** the enemy closest to the screen-centre ray within the angle and range, seen by the actor; drawn on the same HUD window as the labels. `quickdraw.hit_key` is wrapped so quick melee stays quiet while the middle mouse pings.

## Known limitations

- Shooting without aiming still fires from the camera, toward the ground. Aim (right mouse) to shoot.
- Switching between the tactical and the aiming view is an instant cut.

## Roadmap ideas

- Twin-stick mode: aim at the mouse cursor with a laser (`game.ui2world`), shoot from the body.
- MCM options for key, angle and zoom.
- Free "planning" camera with slowed time.

## License

GPL-3.0
