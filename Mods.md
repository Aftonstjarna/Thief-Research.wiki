> [Home](Home) · [Mods and Setup](Research#mods-and-setup) · Mods & Config Paths

# Mods, KEX packaging, and config paths

Reference for standalone Aftonstjarna mods in `mods/`, KEX `.kpf` Squirrel
packaging conventions, and Proton active configuration paths for *Thief: The
Dark Project Remastered*.

| At a Glance | Details |
|---|---|
| **Category** | [Mods and Setup](Research#mods-and-setup) |
| **Scope** | 14 standalone `ae_*` / `ae-mcm` mods, `.kpf` packaging rules, Proton/Wine/Heroic paths |
| **Config Path** | Steam Proton: `.../compatdata/4200960/pfx/drive_c/users/steamuser/Saved Games/Nightdive Studios/Thief Remastered/` · GOG/Heroic: `<wine_prefix>/drive_c/users/<username>/Saved Games/Nightdive Studios/Thief Remastered/` |

---

## Standalone mods (`mods/`)

| Mod | Archive | Title & Version | Summary |
|---|---|---|---|
| Classic Character Contrast | `mods/ae_c3.kpf` | *Classic Character Contrast* v1.1.0 | Per-character OG calibration across all 59 remastered character diffuse textures (`mesh/txt16/*.dds`) against `thief.kpf` using monotone PCHIP luminance curves and vibrance saturation matching, plus `env/env_def` reduction across 49 character `.mtl` files. |
| Commitment Issues | `mods/ae_ci.kpf` | *Commitment Issues* v1.9.0 | Blocks quicksave/quickload via `qs_hook` and displays `Blocked: ...` with `[CAUTION]` / `[CAUTION] (N)` (via `qs_show_alert_level 1`) for weapon-raised searching (`AIInvest`), `[DANGER]` for combat, or low HP below the configured percentage of difficulty `MAX_HP`, and built-in MCM integration. |
| Detection Notification | `mods/ae_dn.kpf` | *Detection Notification* v1.1.0 | Standalone `IDarkOverlayHandler` watching `DrAchDetected` for `0 -> 1` transitions, matching the end-level `Detected?` stat and Steam `Ghost` achievement. Displays `[DETECTED]` (or `[DETECTED] by <AI> (<id>)` with `detect_notify_show_source 1`), supports repeat-on-detection notifications (`detect_notify_repeat 1`), and optional `[CAUTION]` / `[DANGER]` status updates. |
| Director Tools | `mods/ae_dt.kpf` | *Director Tools* v1.0.2 | Video capture and sandbox toolkit providing Godmode, AI Disable (via removable `M-DtAiDisabled` metaprop), AI Sleep toggle, free-flight Noclip, Zero Gravity, configurable Superspeed (`100%`–`500%`), automatic save-time tool suspension (`OnDatabaseSave` / `OnDatabasePostSave`), optional HUD toggle notices, and MCM keyboard/gamepad hotkeys. |
| Green Gaslights | `mods/ae_ggl.kpf` | *Green Gaslights* v1.0.0 | Overrides `pal/darkpal.pcx` index `231` (`#746F44` → `#0F4903`) to restore the classic 16-bit dark emerald green glow on streetlamps (`ElectricLampOutsideBall`) and collector towers (`Colltower *`) in 32-bit rendering across Remastered and NewDark. |
| Lantern | `mods/ae_lantern.kpf` | *Lantern* v1.1.1 | Clean-room portable lantern in the item slot / Items Wheel with procedural streetlamp-head meshes (`aelant.bin` / `aelanth.bin`), selectable vanilla models (`lantern`, `roblant`, `hlamp` with live candle flame and 45°-rotated chains), live Items Wheel/HUD sync, flame-tracked `SelfLit` lighting with wall clipping, droppable lit lantern support, `Auto on Select` / `Use Item to Toggle` activation modes, light-only hotkey toggle, stealth visibility scaling, underwater auto-dousing, flame relighting, MCM settings, and an optional locally generated `ae_lantern_fist.kpf` closed-fist companion (`scripts/patch_closed_fist.py`). |
| Lightgem Crack | `mods/ae_lgc.kpf` | *Lightgem Crack* v1.1.0 | Standalone `IDarkOverlayHandler` drawing a transparent `DarkOverlay.DrawBitmap` crack (`intrface/lg_crack.png` + `intrface/lg_crack.mtl` `ui_scale 90 28`) across the lightgem crystal when `DrAchDetected` is set, with a one-shot glass-shatter sound effect (`snd/sfx/lg_crack.wav`, `lg_crack_sound` setting) played via `Sound.PlayAmbient` on `DrAchDetected` `0 -> 1` transitions, native HUD hiding (`HideInterface` / `inv_enabled`), preview mode, alignment offsets, and MCM support. |
| Lockpick Toggle | `mods/ae_lpt.kpf` | *Lockpick Toggle* v1.0.0 | Single-key Square ↔ Triangle lockpick toggle (`set lpt_toggle 1`) reading active selection via `DarkUI.InvItem()` and checking owned picks via `Contains` links, with optional `[Lockpick] Square` / `[Lockpick] Triangle` HUD notices (`lpt_notify`) and MCM keyboard/gamepad hotkey support. |
| Loot Shimmer | `mods/ae_ls.kpf` | *Loot Shimmer* v1.0.0 | Standalone `IDarkOverlayHandler` playing a player-only mono 3D positional shimmer loop (`snd/sfx/ae_lootsp.wav`, `Sound.PlayAtObject` with `schema_id = 0`) on the closest nearby uncollected loot (including chest, footlocker, and NPC belt loot) with native room acoustics and distance attenuation, immediate collection cutoff, optional mute-until-Expert-loot-target mode, and MCM settings. |
| Mid-Mission Stats | `mods/ae_mms.kpf` | *Mid-Mission Stats* v2.1.0 | Press a hotkey mid-level (`I` by default when unbound, or bound `"set mid_stats_open 1"`) to view live Mission Stats and optional Campaign Stats in a standalone `IDarkOverlayHandler` window with configurable panel opacity, backdrop dimming, and placement. |
| Mod Configuration Menu (MCM) | `mods/ae-mcm.kpf` + `local/menu/` | *Mod Configuration Menu (MCM)* v1.5.3 | In-game RmlUi Mod Config menu under **Extras** for `cam_user.cfg` settings and `user.bnd` keybinds, persisting overrides in `kexengine.cfg` (`g_region`) via `local/menu/lua/mcm_store.lua`, with **Engine Tweaks** (non-vanilla cvars and Thief 2-style walk/run/creep keybinds documented in [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-Non-Vanilla-Settings-and-Movement-Binds)), live search, **Default Startup FM**, **Advanced: Show Config & Bind Details**, confirmation dialogs, native VMMi / external campaign-load compatibility hooks, and dynamic `.kpf` `mcm.rml` discovery. |
| No Enemy Dark Glow | `mods/ae_neg.kpf` | *No Enemy Dark Glow* v1.1.0 | Replaces `materials/ND-IR_rim.png` with solid black (`#000000`) to remove the unshaded additive Fresnel rim pass on remastered characters and objects in dark rooms while preserving Water and Gas Arrow crystal translucency via `materials/ae_neg_liq_ir.png`. |
| Safe Autosave | `mods/ae_sas.kpf` + `local/menu/sim_map.rml` | *Safe Autosave* v1.1.1 | Periodically autosaves at mission start and on a configurable interval when HP and enemy alert thresholds are safe, supporting single-slot (`File 1`–`File 15` or Quicksave) or static One Mission per Slot mode, rotating hidden backups (`game0100.sav`+), and MCM integration. |
| Transparent Water Crystal | `mods/ae_twc.kpf` | *Transparent Water Crystal* v1.0.0 | Restores deep-blue translucent glass shading to the remastered Water Crystal (`obj/txt16/ND-wcrystal.mtl`) with `force_full_alpha 1`, a `DST_COLOR ZERO` blue tint pass, semi-transparent `$TEXTURE` facets, `env/eng1` reflections, and scrolling `noise.png` shimmer. |

---

## KEX `.kpf` & Squirrel modding notes

For the full list of bound Squirrel services (`DarkUI` / `DrkInv`), `Property` / `sLink` / `cScrMsg` quirks, and overlay/script rules, see [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API).

- **Archive format**: Standard ZIP archives with a `.kpf` extension placed in
  `mods/`, packaged with `ZIP_STORED` (uncompressed), containing:
  - `modinfo.json` (`title`, `author`, `version`, `description`)
  - `sq_scripts/<name>.nut` (auto-loaded by the KEX Squirrel runtime) and/or asset overrides (`materials/`, `snd/`, etc.).
- **Overlay handler pattern**:
  - Subclass `IDarkOverlayHandler`, clean up any prior global instance via
    `DarkOverlay.RemoveHandler(...)` at top-level script reload (never inside
    `DrawHUD()`, which walks the handler list recursively and crashes if a
    handler is removed mid-pass; gate runtime pausing on a flag instead), and
    register via `DarkOverlay.AddHandler(...)`.
  - Store mutable tracking state in a plain Squirrel table (e.g.
    `g_DetectNotifyState <- { ... }`) rather than member fields directly on the
    `IDarkOverlayHandler` subclass to avoid slot issues on native C++ classes.
- **Detecting save/mission reloads in `DrawHUD()`**:
  - Watch `Engine.SimTime()` moving backward, a large forward jump, or `Object.Named("Player")` changing to reset per-mission state cleanly when loading an earlier save without firing again when loading a save where detection already happened.
- **Overriding Fan Mission assets**:
  - Normal `mods/*.kpf` archives load in `mod_path` *after* active FMs, so files bundled in an FM shadow regular mods. See [FM overrides, mod loading order, and uber_mod_path](Research-FM-Overrides-and-Mod-Loading) for ways to override FM files using `./res/` or `uber_mod_path` in `cam_mod.ini`.
- **`DrawTOverlay()` vs `DrawHUD()` and `TOverlay` items** (see [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay)):
  - `DarkOverlay.DrawTOverlayItem(handle)` only renders inside `DrawTOverlay()`, while `DrawBitmap`, `DrawSubBitmap`, `DrawString`, and `DrawLine` run inside `DrawHUD()`. Omitting `DrawTOverlayItem(handle)` on a frame hides that item on that frame; `CreateTOverlayItem` caps active items at `64`.
  - `DarkOverlay.GetBitmap(name, path)` defaults `path` to `"intrface\\"` and loads `.png`, `.dds`, `.tga`, `.pcx`, `.gif`, `.bmp`, and `.cel` `Image` resources.
  - `Engine.GetCanvasSize(wRef, hRef)` fills two `int_ref()` values in 1:1 `TOverlay` pixel space, and `Engine.ConfigGetFloat(name, floatRef)` reads float config variables (`floatRef.tofloat()`).
- **Dynamic keybinds & raw key capture** (see [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay)):
  - `DarkUI.IsCommandBound(cmd)` and `DarkUI.DescribeKeyBinding(cmd)` inspect `user.bnd` bindings filtered to the active input device (KBM vs. gamepad), letting mods fall back to `IDarkOverlayHandler::HandleKey(ch, keycode)` (`DarkOverlay.SetKeyboardInputCapture(true)`) only when unbound and show live keybind prompts.
- **Overlay visibility, sizing, & reload state**:
  - Check `Quest.Get("HideInterface") != 0` in `DrawHUD()` to hide with the native HUD, measure text dynamically with `DarkOverlay.GetStringSize(text, wRef, hRef)` (`int_ref()`), read the active map via `Version.GetMap(str)`, and initialize reload-persistent flags with `if (!("g_..." in getroottable()))`.
- **Property, velocity, link, and `HandleKey` quirks** (see [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)):
  - Use 4-argument `Property.Set(obj, prop, "", val)` for single-field properties, `Property.Get`/`Set` on `PhysState` (`"Velocity"`) and `PhysControl` (`"Velocity"`) instead of nonexistent `Physics.GetVelocity`/`SetVelocity`, `sLink(l)` instead of `LinkSource`/`LinkDest`, `Engine.SimTime() / 1000.0`, and `ch` (not colliding numeric scan codes) for printable keys in `HandleKey(ch, keycode)`.
- **Inventory selection APIs on `DarkUI`**: `InvItem()` (`0x14030d060`), `InvWeapon()` (`0x14030d100`), and `InvSelect(...)` (`0x14030d1a0`) are bound in the `DarkUI` method table (`0x140f33aa0`) rather than `DrkInv` (`0x140f339f0`), and `dark.gam` defines lockpick archetypes in mixed case (`LockPickSM` / `LockPickLG`).

---

## Linux (Proton / Wine / Heroic) config paths & `user.bnd` bindings

Under Linux/Steam Proton, the active user configuration directory is stored in the
Steam compatdata prefix:

```text
/home/<username>/.local/share/Steam/steamapps/compatdata/4200960/pfx/drive_c/users/steamuser/Saved Games/Nightdive Studios/Thief Remastered/
  cam_mod.ini
  cam_user.cfg
  kexengine.cfg
  user.bnd
```

For GOG / Heroic installs under Wine or Proton, the config folder is stored in
that prefix under the Windows username (`<username>` instead of `steamuser`):

```text
<wine_prefix>/drive_c/users/<username>/Saved Games/Nightdive Studios/Thief Remastered/
```

- **GOG `-local` flag**: GOG installs launch without `-local` by default. Mods that ship `local/` overrides (such as MCM) require adding `-local` in GOG Galaxy, a standalone GOG shortcut, or Heroic Game Settings.
- **Heroic cache caveat**: Heroic caches `GamesConfig/1477689565.json` in memory while open, so external `-local` edits take effect only after restarting Heroic or re-saving Game Settings inside Heroic.
- **Amethyst Mod Manager plugin**: For managing `.kpf` archives and `local/` overrides through Amethyst Mod Manager on Linux or Windows, see [thief-amm-plugin](https://github.com/Aftonstjarna/thief-amm-plugin) (`v1.0.0`).

### Skipping to the end-level screen without an `End` key

The default mission skip binding in `user.bnd` is:

```text
bind end+alt+ctrl+shift win_mission
```

On keyboards without an `End` key, replace `end` in the active `user.bnd` (for
example with `backspace`):

```text
bind backspace+alt+ctrl+shift win_mission
```

*(Note: `win_mission` opens the debrief/stats screen so you can inspect
`Detected?: Yes / No`, but sets `MISSION_SKIP = 1`, which disables Steam
achievement unlocks for that skipped mission.)*

---

## See also

- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading)
- [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
