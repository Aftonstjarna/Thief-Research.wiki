> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · Squirrel Cheats, Physics & AI Control

# Squirrel cheats, physics control, and AI suppression

Verified engine cheat-gate checks, KEX Squirrel API quirks (`thiefee.kpf`),
and achievement-safe sandbox patterns used in **Director Tools**
(`mods/ae_dt.kpf`).

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `Thief1Remastered.exe` (launch `1.1.7314` & Steam `1.1.7352.0`), `base.kpf`, `mods/thiefee.kpf`, `mods/ae_dt.kpf` |
| **Key Targets** | `[0x140f6da00]`, `0x14f71eb00` / `0x14f721c80` (`g_bCheatsEnabled`), `noclip`, `unfly`, `aiawareofplayer`, `player_light`, `light_scale`, `show_lightmap`, `light_bright`, `IDarkOverlayHandler.HandleKey` |

**Contents:** [Engine cheat command gates (`Thief1Remastered.exe`)](#engine-cheat-command-gates-thief1remasteredexe) · [Original Thief / Dark Engine console commands in Remastered](#original-thief--dark-engine-console-commands-in-remastered) · [Squirrel API quirks (`thiefee.kpf`)](#squirrel-api-quirks-thiefeekpf) · [Achievement-safe Squirrel patterns (`ae_dt.kpf`)](#achievement-safe-squirrel-patterns-ae_dtkpf) · [See also](#see-also)

---

## Engine cheat command gates (`Thief1Remastered.exe`)

`Thief1Remastered.exe` separates command context checks from the cheat/achievement lock:

- **`[0x140f6da00]` (command context bitmask)**: Checks whether a game context is active (`& 1` requires in-game mode `HK_GAME_MODE`; non-zero requires any active context).
- **`0x14f71eb00` (`g_bCheatsEnabled` cheat gate)**: Flipped by the KEX console command `enable_cheats <true|false|int>` (`0x1403383e0`) or loaded from the `enable_cheats` config key (`0x14045daf1`). Enabling cheats sets bit `0` of `[0x141578748] + 0x8` and prints `"Cheats have been enabled. All achievements will be disabled."`

| Command / Function | Address / Gate | Behavior & Notes |
|---|---|---|
| `noclip` | `0x140336440` → `0x140492e10`; checks `[0x140f6da00] & 1` and `0x14f71eb00` | Blocked unless cheats are enabled (which disables achievements); setting `enable_cheats 1` in `cam_user.cfg` alone did not unlock it in-game. |
| `unfly <integer>` | KEX table only (`0x1414ae2d8` → `0x1403363e0` → `0x140492da0`); checks `[0x140f6da00] & 1` only | **No cheat gate and leaves achievements enabled.** Inverted argument: `unfly 1` (any non-zero int) calls `0x140518120(player, 0.0f)` (`PhysSetGravity`) and writes `320.0f` (`0x43a00000`) air damping to `playerPhysModel + 0xa0`; `unfly 0` restores gravity to `1.0f` and resets `+0xa0` to `0.0f`. Absent from the legacy Dark Engine table, so Squirrel `Debug.Command` cannot resolve it directly. |
| `aiawareofplayer` / `ai_aware_of_player` | Dark table (`0x140f3e060` / `0x140f3e088` → `0x1403d3050`) and KEX table (`0x1414ad878` / `0x1414ad898` → `0x1403332a0`); checks `0x14f71eb00` | Exact aliases gated by `0x14f71eb00` (blocked unless cheats are enabled; `cam_user.cfg` alone did not unlock it in-game). Accepts `0`, `1`, or no argument (toggles) and writes global `0x140f39e10` (default `1`, prints `"Set AI Aware to %d"`). When `0`, AI awareness/vision checks (`0x1403bfa91`, `0x1403c05ab`, `0x1403c0682`, `0x1404156ca`) skip the `Player` object (`0x14f71eb78`), making NPCs ignore you. Sibling `aiforgetplayer` (`0x1403d30b0`, flag `0x14f720594`) sits right next to it in both tables behind the same `0x14f71eb00` gate. |
| `ai_sleep_all` / `ai_wake_all` | Exposed via `Debug.Command` | Works directly mid-mission without setting internal cheat flags. |
| `Physics.SetGravity` / `Physics.GetGravity` | Squirrel `Physics` service | Works directly mid-mission on the `Player` object. |
| `DrkInv.AddSpeedControl` / `RemoveSpeedControl` | Squirrel `DrkInv` service | Works directly mid-mission for movement multipliers. |

Compared to `noclip`, `unfly` leaves world/terrain collisions active and adds no `NoclipTimeScale` speed scaling, while the legacy `fly` bind (`0x140f6e450` → `0x14002d730`) is a stub (`xor eax, eax; ret`), so `unfly 1` provides damped zero-gravity hover (without full noclip). Setting `CollisionType = 0` on `Player` also fails as a noclip replacement: it only affects object-to-object collisions and does not disable world/terrain brush collisions. Likewise, setting `AI_Team = 0` (Neutral) on `Player` leaves AIs hostile/alerting normally.

---

## Original Thief / Dark Engine console commands in Remastered

Verified against Steam `1.1.7352.0` (`Thief1Remastered.exe`, SHA-256 `794f41e73f0d978f94ad6b999a14a49d8ffa7af04c073c0ed617ae36a0176c1f`) and `base.kpf`.

Remastered exposes two separate command tables:

- **KEX console (`~`)**: exposes bridged Dark Engine commands alongside native KEX commands (such as `listvars`, `find`, `screenshot`, `condump`, and `mod_*`).
- **Legacy Dark Engine command table**: invoked by `user.bnd` bindings or Squirrel `Debug.Command`. Several entries remain in one table without being bridged to the other.

Across the entire binary in `1.1.7352.0`, `g_bCheatsEnabled` (`0x14f721c80`, flipped by `enable_cheats 1`) gates **6** unique commands (8 names including aliases): `add_hp`, `aiawareofplayer` / `ai_aware_of_player`, `aiforgetplayer` / `ai_forget_player`, `noclip`, `summon_obj`, and `summon_obj_at`. Turning on `enable_cheats` disables achievements for the session.

> [!NOTE]
> **FullBright / diffuse-only rendering:** `Thief1Remastered.exe` has no `fullbright`, `r_fullbright`, `light_bright`, `lit_obj_toggle`, or `wireframe` command. `show_lightmap` (`0x14150b258`) is a dead flag with zero renderer references, and the KEX HLSL shaders (`base.kpf :: progs/hlsl/DarkWorldRep.shader.resource`, `DarkMDModel.shader.resource`, `DarkMMModel.shader.resource`) have no global fullbright or unlit uniform. True diffuse-only rendering requires overriding those compiled shaders under `-local` (`local/progs/hlsl/...`; `reloadshader` at `0x1401209d0` remains in the Dark Engine command table for live reloads).

### Lighting, rendering, and display

| Command | Remaster Status | Needs `enable_cheats` | Notes & Verified Behavior (`1.1.7352.0`) |
|---|---|---|---|
| `anim_light_reset` | Works (KEX console) | No | Wrapper `0x140339560` → `0x140554ef0`; resets animated lights. |
| `contrast` | Works (KEX + Dark) | No | Wrapper `0x140337f40` → `0x140544270`. |
| `fullbright` / `r_fullbright` | Absent | — | Missing from `Thief1Remastered.exe` and KEX shaders; no built-in diffuse-only mode. |
| `gamma` / `gamma_up` / `gamma_down` / `gamma_delta` | Works (KEX + Dark) | No | Post-process display adjustment (`0x140338000`, `0x140337b10`, `0x140337cc0`, `0x140337e70`); KEX also exposes `r_vid_gamma`, `r_vid_brightness`, and `r_vid_contrast`. |
| `light_bright` | Absent | — | DromEd command still listed in `base.kpf :: defaults/menus.cfg`, compiled out of `Thief1Remastered.exe`. |
| `light_scale <float>` | Works (KEX + Dark) | No | Wrapper `0x140334ea0` → `0x140f813f8` (default `32.0`); divides dynamic/object light brightness (`0x14055e76a`), so smaller values brighten dynamic/object lights without flattening baked world lightmaps. |
| `lit_obj_toggle` | Absent | — | Classic Dark Engine command compiled out of `Thief1Remastered.exe`. |
| `player_light <int>` | Works (KEX + Dark) | No | Wrapper `0x140334f10` → `0x141853e80` (read at `0x140571e07` / `0x140571ed8`); attaches a dynamic white point light to the player. |
| `reloadshader` | Dark table only | No | `0x1401209d0`; present in the Dark Engine command table (not bridged to the KEX console) for reloading shaders. |
| `render_info` | Works (KEX + Dark) | No | Wrapper `0x140334bf0` → `0x140458f50`; prints rendering statistics. |
| `set_bloomscale` / `set_bloomprescale` / `set_bloom_threshold` / `set_bloom_range` / `set_bloom_saturation` | Works (KEX + Dark) | No | Active post-process bloom controls (`0x1403382d0`–`0x1403384b0`). |
| `set_fov` | Works (KEX console) | No | Wrapper `0x140338210`; adjusts field of view. |
| `set_postprocess` | Works (KEX + Dark) | No | Wrapper `0x140338270` → `0x140f82cb4`; toggles post-processing. |
| `show_lightmap` | Inert (dead flag) | No | Registered (`0x140334bd0` toggles `0x14150b258`), but `0x14150b258` has zero renderer references. |
| `show_sim_time` | Works (KEX + Dark) | No | Wrapper `0x140339e60` → `0x1401acb00`. |
| `show_stats` | Works (KEX + Dark) | No | Wrapper `0x1403395b0` → `0x14019e600`. |
| `wireframe` | Absent | — | Missing as a console command in `Thief1Remastered.exe`. |

### Cheats, player, physics, and camera

| Command | Remaster Status | Needs `enable_cheats` | Notes & Verified Behavior (`1.1.7352.0`) |
|---|---|---|---|
| `add_hp` | Works (KEX console) | **Yes** | Wrapper `0x140337540`; checks `g_bCheatsEnabled` (`0x14f721c80`). |
| `cam_attach` | Works (KEX console) | No | Wrapper `0x140337350`; attaches camera to an object ID. |
| `cam_to_player` | Absent | — | Missing; use `cam_track 0` or `player_cam_control` instead. |
| `cam_track <obj_id>` | Works (KEX console) | No | Wrapper `0x140337420`; checks in-game context (`[0x140f70a10] & 1`) only, with no cheat gate (`0` returns to player). |
| `cash_bonus` | Absent (config only) | — | Config variable only, absent from both command tables. |
| `enable_cheats <0\|1\|true\|false>` | Works (KEX console) | — | Wrapper `0x1403396a0`; writes `g_bCheatsEnabled` (`0x14f721c80`) and disables achievements when enabled. |
| `fly` | Inert (stub) | No | Legacy Dark Engine bind stub (`xor eax, eax; ret`); absent from KEX console table. |
| `give` / `god` | Absent | — | Never existed as native Dark Engine commands; use `summon_obj` (with `enable_cheats 1`) or Squirrel `SlayResult = 3`. |
| `halt_player` | Works (KEX console) | No | Wrapper `0x140337270`; zeroes player movement. |
| `log_player_pos` | Works (KEX + Dark) | No | Wrapper `0x140339b50` → `0x1401a0fa0`. |
| `move_game_camera` | Works (KEX + Dark) | No | Wrapper `0x1403397b0` → `0x1401a1090`. |
| `noclip` | Works (KEX console) | **Yes** | Wrapper `0x140337700` → `0x140494240`; requires in-game context and `g_bCheatsEnabled`. |
| `player_cam_control` / `player_cam_load` / `player_cam_save` | Works (KEX console) | No | Wrappers `0x1403372f0`, `0x140337810`, `0x140337750`. |
| `scale_player_speed <float>` | Works (KEX + Dark) | No | Wrapper `0x14033a1b0` → `0x1401acac0`; no cheat gate. |
| `scale_sim_time <float>` | Works (KEX + Dark) | No | Wrapper `0x14033a150` → `0x1401acab0`; no cheat gate. |
| `summon_obj` / `summon_obj_at` | Works (KEX + Dark) | **Yes** | Wrappers `0x1403347d0` / `0x140334990` → `0x140433c30` / `0x140433d30`; gated by `g_bCheatsEnabled`. |
| `teleport_player` / `teleport_to_obj` | Works (KEX + Dark) | No | Wrappers `0x1403398d0` / `0x1403399e0` → `0x1401a1280` / `0x1401a12d0`; no cheat gate. |
| `time_passes` | Works (KEX + Dark) | No | Wrapper `0x14033a0a0` → `0x1401accd0`; toggles simulation clock. |
| `unfly <int>` | Works (KEX console) | No | Wrapper `0x1403376a0`; inverted arg (`1` enables damped zero-gravity hover, `0` restores gravity); absent from Dark table. |
| `unstick_player` | Works (KEX + Dark) | No | Wrapper `0x140337a60` → `0x1404e2100`. |
| `win_mission` | Works (KEX + Dark) | No | `0x140433bb0`; skips to debrief and sets `MISSION_SKIP = 1` (blocks achievement unlock for that mission). |

### AI control and debug

| Command | Remaster Status | Needs `enable_cheats` | Notes & Verified Behavior (`1.1.7352.0`) |
|---|---|---|---|
| `ai_aware_of_player` / `aiawareofplayer` | Works (KEX + Dark) | **Yes** | Wrapper `0x140334560` → `0x1403d4310`; gated by `g_bCheatsEnabled`. |
| `ai_draw_cells` / `ai_dump_all` / `ai_test_cells` / `ai_watch_me` | Absent | — | DromEd / debug AI commands compiled out of `Thief1Remastered.exe`. |
| `ai_forget_player` / `aiforgetplayer` | Works (KEX + Dark) | **Yes** | Wrapper `0x140334670` → `0x1403d4370`; gated by `g_bCheatsEnabled`. |
| `ai_sleep_all` / `ai_wake_all` / `ai_wake` | Works (KEX + Dark) | No | Wrappers `0x140334300`, `0x1403343a0`, `0x140334470`; no cheat gate. |

### Quests, scripts, config, and media

| Command | Remaster Status | Needs `enable_cheats` | Notes & Verified Behavior (`1.1.7352.0`) |
|---|---|---|---|
| `automap` / `debrief` / `main_menu` / `quit_game` | Works (KEX + Dark) | No | Standard UI/mode transitions (`0x14041b050`, `0x14041efb0`, `0x140449860`, `0x140336e20`). |
| `dump_cmds` / `dump_props` / `dump_props_full` / `dump_tagblocks_full` | Works (KEX + Dark) | No | Writes command, property, and tagblock lists to disk (`0x140336c90`, `0x140491f60`, `0x140491f70`, `0x1404921a0`). |
| `eval` / `get` / `set` / `unset` | Works (KEX + Dark) | No | Dark Engine config variable commands (`0x1403360f0`–`0x1403369e0`); `set` does not persist to `cam_user.cfg` (see [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)). |
| `flash` | Works (KEX + Dark) | No | Wrapper `0x140337ab0` → `0x140544230`; triggers screen flash effect. |
| `movie` | Works (KEX + Dark) | No | Wrapper `0x14033a600` → `0x140331000`. |
| `play_schema` / `halt_schemas` | Absent | — | DromEd audio commands compiled out of `Thief1Remastered.exe`. |
| `quest_create` / `quest_create_mis` / `quest_get` / `quest_delete` | Works (KEX + Dark) | No | Wrappers `0x140335890`–`0x140335b70`; classic `quest_set` is absent (use `quest_create` / `quest_create_mis`; KEX also adds `quest_data_list` and `quest_data_get`). |
| `quick_load` | Dark table only | No | `0x140440e40`; present in the Dark Engine bind table, unbridged in the KEX console table (`quick_save` is in both at `0x140440d40`). |
| `screen_dump` | Works (KEX + Dark) | No | Wrapper `0x140337160` → `0x140493b10`; KEX also provides `screenshot` (`0x140077690`). |
| `script_load` / `script_drop` / `script_drop_all` / `script_test` | Works (KEX + Dark) | No | Wrappers `0x140338f50`, `0x140339130`, `0x140338e70`, `0x140338b00`. |
| `toggle_mouse` / `toggle_overlay` | Inert (stub) | No | Bridged to empty `ret 0x0` stub `0x14002b5c0` in the KEX table. |

---

## Squirrel API quirks (`thiefee.kpf`)

Verified against `mods/thiefee.kpf` (`sq_scripts/defines/defines_props.nut`,
`sq_scripts/libs/player.nut`, `sq_scripts/libs/ND/camera.nut`,
`sq_scripts/libs/ND/math.nut`, and `sq_scripts/debug/handler.nut`):

- **`Property.Set` takes 4 arguments**: single-field properties still require
  `""` as the field name (`Property.Set(player, "SlayResult", "", 3)`). Calling
  `Property.Set` with 3 arguments raises an exception (often hidden when wrapped
  in an empty `catch` block).
- **No `Physics.GetVelocity` / `Physics.SetVelocity`**: those methods are not
  exposed on Squirrel's `Physics` table (`thiefee.kpf` only uses
  `Physics.LaunchProjectile`, `Physics.SubscribeMsg`, and `Physics.ValidPos`).
  Read and write velocity through object properties instead:
  - `Property.Get(obj, "PhysState", "Velocity")` / `Property.Set(obj, "PhysState", "Velocity", vec)`
  - `Property.Get(obj, "PhysControl", "Velocity")`
- **No global `LinkSource()` / `LinkDest()`**: wrap link handles in `sLink(l)`
  to access `link.source`, `link.dest`, and `link.flavor`.
- **`Engine.SimTime()` units**: returns integer milliseconds (so frame deltas
  divide by `1000.0`). `GetTime()` is a `SqRootScript` method and is not
  available inside `IDarkOverlayHandler.DrawHUD()`.
- **`IDarkOverlayHandler.HandleKey(ch, keycode)`**:
  - Receives ASCII character codes in `ch` and flags + scancode/keycode in
    `keycode` (`(keycode & KB_FLAG_DOWN) != 0`, `keycode & ~KB_FLAG_DOWN`).
  - Mixing numeric scan codes with printable keys collides (for example ASCII
    Space `32` collides with AT scan code `32` for `D`). Match Space (`' '` /
    `32`) and letters on `ch`, and restrict numeric codes to non-printable
    modifiers such as Ctrl (`29`, `157`) and Shift (`42`, `54`).
  - Does not receive raw gamepad buttons (and Dark Engine ignores Jump while the
    player is airborne).
- **Detecting AIs in Thief 1 (`dark.gam`)**: `Object.Named("AI")` returns `0`.
  Scan entity IDs (`1..4096`) and check:
  `Property.Possessed(id, "AI") || Property.Possessed(id, "AI_Team") || Object.InheritsFrom(id, Object.Named("Creature"))`.

---

## Achievement-safe Squirrel patterns (`ae_dt.kpf`)

- **Godmode without HUD overflow**:
  - Set `SlayResult = 3` (`No Effect`), keep `HitPoints` topped up to the
    player's normal `MAX_HP`, and clamp downward velocity
    (`PhysState.Velocity.z < -22.0` → `-22.0`) when not noclipping so tall drops
    do not trigger lethal fall damage.
  - Leave `MAX_HP` at its original value (`16`–`24`); raising `MAX_HP` to `10000`
    causes Thief's HUD to render hundreds of health shields across the bottom
    bar and pushes the light gem off-screen.
- **AI Disable via metaprop (`M-DtAiDisabled`)**:
  - Define a gamesys metaprop (`M-DtAiDisabled` in `gamesys.dml`) carrying
    `AI_Vision = Null`, `AI_Hearing = Null`, and `AI_AlertCap = (0) None`, attach
    it to each AI when AI Disable is active, call `AI.ClearAlertness(id)`, run
    `Debug.Command("ai_forget_player", "")`, and destroy `AIAwareness` /
    `AIAttack` / `AITarget` links targeting `Player` via `sLink(l)` +
    `Link.Destroy(l)`.
  - Applying a removable metaprop avoids writing zeroed senses directly onto
    per-AI object properties, which can otherwise remain baked into savegames
    if the player saves while AI Disable is enabled.
- **Save-safe tool suspension (`OnDatabaseSave` / `OnDatabasePostSave` / `OnDatabasePostLoad`)**:
  - Hook `OnDatabaseSave()` on `Player` (`SqRootScript`) to set a suspension
    flag and strip active tool state (godmode, `M-DtAiDisabled`, AI sleep,
    noclip, zero-gravity, and speed control) immediately before serialization.
  - Re-poll and re-apply active toggles in `OnDatabasePostSave()` and
    `OnDatabasePostLoad()`, and guard `DrawHUD()` / timer polls while suspended
    so saved games remain clean even if Director Tools is uninstalled later.
- **Free-flight Noclip**:
  - Combine `Physics.SetGravity(player, 0.0)`, `PhysState.Velocity = vector(0, 0, 0)`,
    and per-frame `Object.Teleport(player, pos, Object.Facing(player))` along
    the camera look vector derived from `Camera.GetFacing()` (`pitch = facing.y`,
    `yaw = facing.z`, `forward = vector(cos(pitch)*cos(yaw), cos(pitch)*sin(yaw), -sin(pitch))`).
  - Support both `HandleKey` WASD / `Space` / `C` / `Ctrl` / `Shift` input on
    keyboard and Left Stick movement on controller (via `PhysControl.Velocity` /
    `PhysState.Velocity` / position delta projection onto horizontal forward &
    right axes, flown along 3D `forward`).

---

## See also

- [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles)
- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [Mods, KEX packaging, and config paths](Mods)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
