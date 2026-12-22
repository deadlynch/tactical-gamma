# tactical-gamma

A camera system for [S.T.A.L.K.E.R. G.A.M.M.A.](https://www.stalker-gamma.com/) / Anomaly that turns the mouse wheel into a perspective selector. You start in the usual first person; scroll back to go over the shoulder, then third person, then up to an overhead **tactical view**. Aiming, buildings, reloads and dialogs drop you into first person by themselves.

It is pure Lua: one script plus a small UI layout file. There are no engine changes and no new models or textures, and it does not touch your saves.

## Quick start

1. Download **`Tactical-Camera-vX.Y.Z.zip`** from the [latest release](https://github.com/deadlynch/tactical-gamma/releases/latest).
2. In Mod Organizer 2, install it from the archive and enable it (details below).
3. Start the game, load a save and **scroll the mouse wheel back**.

## Perspectives

The mod is always on. The mouse wheel moves through these, continuously:

| wheel | perspective |
|---|---|
| all the way back (up to 70 m) | **tactical**, overhead, for planning |
| middle (about 3–8 m) | **third person**, centred behind and above |
| almost all the way forward (1–1.5 m) | **over the shoulder**, with a `+` for hip fire |
| one notch further | plain **first person**, as in the base game |

In first person, **wheel back** goes out to over the shoulder (1 m) and **wheel forward** still selects the next weapon, as usual. Outside first person the wheel never switches weapons. While aiming, it keeps working the scope as usual, and in menus it scrolls the menu.

**F6** is a shortcut: it jumps between first person and the last outside view you used.

## Controls

| input | outside first person |
|---|---|
| **mouse wheel** | zoom (see above). Close in, the camera moves over your right shoulder; far out it centres above you |
| **WASD** | walk as usual; the camera stays behind and above |
| **mouse left/right** | turn; the camera orbits with your view |
| **mouse up/down** | orbits the camera vertically: back = lower, down to below your head looking up (-35°, never into the ground); forward = almost straight down (85°) |
| **use key (F)** | acts on the nearest target within 2.5 m (marked `[F]`): picks up a loose item, loots a stalker or mutant corpse, opens a box, or talks to a stalker |
| **middle mouse** | pings the enemy under the screen centre, in every perspective including first person |
| *(screen centre `+`)* | the crosshair: your character's head and weapon follow whatever is under it, and **hip fire** (left mouse without aiming) goes there |
| **right mouse (aim)** | switches to normal first-person aiming; releasing the aim returns to the view you had (works with hold and toggle aim) |
| **F6** | first person ↔ last outside view |

### First person when it matters

Any outside view steps aside for first person, and returns by itself, when:

- you **aim** (right mouse);
- map geometry **hides your character** from the camera (see below);
- your **hands are busy**: reloading (any weapon type), or an FDDA Redone action such as eating, drinking, bandaging, backpack, headgear, skinning or item pickup;
- you **talk** to someone: your character turns to the NPC, the dialog opens in first person, and the outside view returns when it ends;
- you **loot a stalker corpse**: your character turns to the body and the search (with FDDA Redone's animation) happens in first person; the outside view returns when you close the inventory.

### Enemy ping

Point the screen centre at an enemy and press the **middle mouse** button. It works in every perspective: the outside views, and first person (plain, aiming or through binoculars).

- `v Name  34 m` appears over the target: red for hostile stalkers, orange for mutants.
- Only enemies **your character can see** can be pinged (`db.actor:see`), so there is no marking through walls.
- The mark follows the target while you see it, then stays at the last known position. It lasts 30 s and fades over the last 10 s. Up to 8 marks, oldest dropped first.
- G.A.M.M.A. Close Quarter Combat puts **quick melee** on the middle mouse too. While it stays there, the ping wins and quick melee is silenced. **Move quick melee to another key** in *Options → Controls* (a side mouse button works well) and both work everywhere. The change applies right away, no restart needed.

### Buildings and tunnels

When map geometry hides your character from the camera (a roof, a floor above, a tunnel, a tall wall), the view drops to first person on its own. It returns to the outside view once the camera can see you again. Short delays (0.3 s to enter, 0.7 s to leave) keep it from flickering in doorways and under awnings.

### Loot labels

Within 5 m, loose items (light yellow), stalker and mutant corpses (pale red) and friendly or neutral stalkers you can talk to (light green) get a floating name label that fades with distance. The nearest one within reach turns white with the use key in front: `[F] Knife`.

Boxes and stashes get a label only as the `[F]` target, so they stay discreet. An unknown stash is empty until you get its tip, so this gives nothing away. Thrown bolts are skipped.

## Requirements

- G.A.M.M.A. or Anomaly 1.5.x with [demonized's modded exes](https://github.com/themrdemonized/xray-monolith). GAMMA already ships them. The script uses `level.set_cam_custom_position_direction`, `get_actor_direction`/`set_actor_direction` and the `actor_on_weapon_zoom_in/out` callbacks.

## Install (Mod Organizer 2)

1. Download **`Tactical-Camera-vX.Y.Z.zip`** from the [latest release](https://github.com/deadlynch/tactical-gamma/releases/latest). It has `gamedata/` at its root, ready for MO2.
   *Don't* use GitHub's green "Code → Download ZIP": that archive has an extra top folder plus the README and license, and MO2 will not find `gamedata/` in it.
2. In MO2, click the **Install a new mod from an archive** button (the CD icon at the top left) and pick the zip. Name the mod, for example *Tactical Camera*.
3. **Tick it** in the left pane. Any position in the load order works, because it only adds files and overrides nothing; the bottom of the list is a safe choice.
4. Launch the game **from MO2** as usual.

**Updating:** install the new zip over the old mod (MO2 offers *Replace*). Close the game first: MO2 only exposes new or changed files to a freshly started game.

**Manual install (no MO2):** copy the `gamedata` folder from the zip into the Anomaly folder, merging with the existing `gamedata`.

## Uninstall

Untick or remove the mod in MO2. Nothing is stored in your saves, so they keep working.

## Compatibility

- **Required:** demonized's modded exes (GAMMA already has them).
- **FDDA Redone** (part of GAMMA): eating, bandaging and the other FDDA actions switch to first person. Without it, reloads still do.
- **G.A.M.M.A. Close Quarter Combat** (part of GAMMA): its quick melee shares the middle mouse with the ping. Rebind quick melee to keep both (see [Enemy ping](#enemy-ping)).
- Other camera mods that also move the player camera (third-person or freecam mods) may fight with this one. Use one at a time.
- Tested on G.A.M.M.A. 0.9.5.1.

## Troubleshooting

- **Scrolling back does nothing:** make sure the mod is ticked in MO2 and the game was started after installing. Indoors, the camera waits until it can see you, so step outside.
- **No labels or pings, but the camera works:** the UI file was added while the game was running. Restart the game.
- **After a crash, your body shows in first person or hip fire feels off:** the game closed while an outside view was on, so two settings it changes temporarily were not restored. Open the console (`~`) and type `show_actor_body 0` and `g_aimpos 1`.
- **Crash or error:** the log is in `anomaly/appdata/logs/`. Open an issue with the lines around `tactical_cam`.

## Settings

Edit the constants at the top of `gamedata/scripts/tactical_cam.script`:

| constant | default | meaning |
|---|---|---|
| `KEY` | `DIK_keys.DIK_F6` | shortcut: first person ↔ last outside view |
| `FP_RETURN_DIST` | `1` | wheel back from first person comes out this far |
| `FP_WHEEL_GRACE_MS` | `500` | after entering first person, the rest of the wheel spin is swallowed |
| `MIN_DIST` / `MAX_DIST` | `1` / `70` | zoom limits: orbit distance from the chest, metres |
| `STEP` | `1.15` | zoom factor per wheel notch |
| `PITCH` | `55` | starting orbit angle above the horizon, degrees |
| `MIN_PITCH` / `MAX_PITCH` | `-35` / `85` | orbit angle limits (negative: below the pivot, looking up) |
| `PITCH_SENS` | `1.0` | orbit degrees per degree of mouse look |
| `PIVOT_UP` | `0.8` | far out, the camera orbits a point this far above the chest, so the screen centre passes over the head |
| `PIVOT_UP_NEAR` | `0.3` | close in, the pivot drops to this height (over the shoulder) |
| `SHOULDER_SIDE` | `0.55` | close in, the pivot moves this far to the right |
| `PIVOT_NEAR_DIST` / `PIVOT_FAR_DIST` | `1.5` / `8` | the pivot blends between its near and far placement over these distances |
| `CAM_MIN_ABOVE_FEET` | `0.4` | the camera never goes lower than this above the feet |
| `SHOW_DOT` | `true` | show the `+` at the screen centre |
| `AIM_DOWN` / `AIM_UP` | `70` / `70` | head/weapon pitch limits in the outside views, degrees |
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

- **Always on:** `actor_on_first_update` starts the mod in plain first person (a "first person" state that suspends the custom camera like aiming does). Wheel and F6 leave and enter it; the wheel's `flags.ret_value` is cleared everywhere except in chosen first person, so it never switches weapons by accident.
- **Camera:** placed every actor update with `level.set_cam_custom_position_direction`, behind and above the chest along the *view* yaw (`get_actor_direction`). Following the body facing made the camera jump, because the legs turn in steps.
- **Visible actor:** first person does not render the body, so `show_actor_body 2` is set while the view is on and the previous value is restored afterwards.
- **Orbit:** the camera orbits a pivot above the chest at the wheel distance, behind the view yaw. Each update reads the view pitch the mouse added since the last frame and moves the orbit angle by that much instead.
- **Invisible crosshair:** the camera ray through the pivot is followed (`ray_pick`, ignoring the actor) to what it hits; the actor's view pitch is then set to look at that point from the head. Aiming down sights therefore starts on the same target, third-person style.
- **Aim:** `actor_on_weapon_zoom_in` suspends the custom camera; `actor_on_weapon_zoom_out` restores it.
- **Hip fire:** the player's shots leave from the camera. With `g_aimpos` off they go to the screen centre (the `+`) instead of along the weapon, so the script turns it off while an outside view is engaged and restores the previous value afterwards.
- **Over the shoulder:** the pivot blends from 0.3 m above the chest and 0.55 m to the right (close) to 0.8 m above and centred (far); the camera looks along the view, so the character sits left of the `+`.
- **Buildings:** a `ray_pick` limited to static geometry (`rq_target.rqtStatic`) runs from the chest to the camera position; NPCs, items and the actor never block it. "Covered" suspends the outside view the same way aiming does.
- **Labels:** `level.iterate_nearest` scans every 300 ms; positions are projected each frame with `game.world2ui` onto a HUD window (`configs/ui/tactical_cam.xml`). If that file is not visible (for example, it was added while the game was running), labels turn off instead of crashing.
- **Use key:** the engine's use ray starts at the camera, which looks at the actor, so it never hits loot. The script takes items with `db.actor:take_item` and opens boxes and mutant corpses with `obj:use(db.actor)`. For stalkers, alive or dead, calls by hand failed: `use()` or `run_talk_dialog` opened the loot screen or nothing, and `ui_inventory.start("loot", corpse)` did nothing with FDDA Redone's body search in the chain. So the script turns your character to the NPC's head (or the corpse's chest), switches to first person and presses the real use key (`level.press_action`) three frames later; the engine then follows its normal path, FDDA animation included.
- **Busy hands:** polled every frame, since animation names differ per weapon and FDDA's motions fire no HUD animation callback: the active weapon in reload state (`get_state() == 7`) or FDDA Redone's action queue running (`lam2.is_running()`, looked up once and skipped when the mod is absent).
- **Ping:** the enemy closest to the screen-centre ray within the angle and range, seen by the actor; drawn on the same HUD window as the labels. The origin is the outside camera, or the real view (`device().cam_pos`/`cam_dir`) in first person. `quickdraw.hit_key` is wrapped: it does nothing while quick melee (`custom24`) is bound to the ping key.

## Known limitations

- Hip fire leaves from the camera, not from the weapon, so something between the camera and your character (a tree, a fence) can stop the shot. Aim (right mouse) when it matters.
- Over the shoulder, aiming down sights is aligned with your body, not the camera, so it starts about half a metre left of the `+`; the gap is negligible at range.
- Switching between the tactical and the aiming view is an instant cut.

## Roadmap ideas

- MCM options for the keys, angles, zoom and timings, so nothing needs editing by hand.
- Free "planning" camera with slowed time.

## License

GPL-3.0
