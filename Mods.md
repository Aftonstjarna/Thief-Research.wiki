> [Home](Home) · Modding & config

# Mods, KEX packaging, and config paths

Reference for standalone Aftonstjarna mods in `mods/`, KEX `.kpf` Squirrel
packaging conventions, and Proton active configuration paths for *Thief: The
Dark Project Remastered*.

---

## 1. Standalone mods (`mods/`)

| Mod | Archive | Title & Version | Summary |
|---|---|---|---|
| Detection Notification | `mods/detect_notify.kpf` | *Detection Notification* v1.0 | Standalone `IDarkOverlayHandler` watching `DrAchDetected` for `0 -> 1` transitions, matching the end-level `Detected?` stat and Steam `Ghost` achievement. Displays `[DETECTED]` (or `[DETECTED] by <AI> (<id>)` with `detect_notify_show_source 1`); optional cfg vars `detect_notify_duration` (default `4000` ms, min `500`) and `detect_notify_show_source` (`0`/`1`). |
| Commitment Issues | `mods/commitment_issues.kpf` | *Commitment Issues* v1.7 | Blocks quicksave/quickload via `qs_hook` and displays `Blocked: ...` with `[CAUTION]` / `[CAUTION] (N)` (via `qs_show_alert_level 1`) for weapon-raised searching (`AIInvest`), `[DANGER]` for combat, or low HP below the configured percentage of difficulty `MAX_HP`. |
| No Enemy Dark Glow | `mods/no_enemy_glow.kpf` | *No Enemy Dark Glow* v1.0 | Replaces `materials/ND-IR_rim.png` with solid black (`#000000`) to remove the unshaded additive Fresnel rim pass on remastered characters and objects in dark rooms. |

---

## 2. KEX `.kpf` & Squirrel modding notes

- **Archive format**: Standard ZIP archives with a `.kpf` extension placed in
  `mods/`, packaged with `ZIP_STORED` (uncompressed), containing:
  - `modinfo.json` (`title`, `author`, `version`, `description`)
  - `sq_scripts/<name>.nut` (auto-loaded by the KEX Squirrel runtime) and/or asset overrides (`materials/`, `snd/`, etc.).
- **Overlay handler pattern**:
  - Subclass `IDarkOverlayHandler`, clean up any prior global instance via
    `DarkOverlay.RemoveHandler(...)` on reload, and register via
    `DarkOverlay.AddHandler(...)`.
  - Store mutable tracking state in a plain Squirrel table (e.g.
    `g_DetectNotifyState <- { ... }`) rather than member fields directly on the
    `IDarkOverlayHandler` subclass to avoid slot issues on native C++ classes.
- **Detecting save/mission reloads in `DrawHUD()`**:
  - Watch `Engine.SimTime()` moving backward, a large forward jump, or `Object.Named("Player")` changing to reset per-mission state cleanly when loading an earlier save without firing again when loading a save where detection already happened.
- **Overriding Fan Mission assets**:
  - Normal `mods/*.kpf` archives load in `mod_path` *after* active FMs, so files bundled in an FM shadow regular mods. See [FM overrides, mod loading order, and uber_mod_path](Research-FM-OVERRIDES-AND-MOD-LOADING) for ways to override FM files using `./res/` or `uber_mod_path` in `cam_mod.ini`.
- **`DrawTOverlay()` vs `DrawHUD()` and `TOverlay` items** (see [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBAR-AND-DARKOVERLAY)):
  - `DarkOverlay.DrawTOverlayItem(handle)` only renders inside `DrawTOverlay()`, while `DrawBitmap`, `DrawSubBitmap`, `DrawString`, and `DrawLine` run inside `DrawHUD()`. Omitting `DrawTOverlayItem(handle)` on a frame hides that item on that frame; `CreateTOverlayItem` caps active items at `64`.
  - `DarkOverlay.GetBitmap(name, path)` defaults `path` to `"intrface\\"` and loads `.png`, `.dds`, `.tga`, `.pcx`, `.gif`, `.bmp`, and `.cel` `Image` resources.
  - `Engine.GetCanvasSize(wRef, hRef)` fills two `int_ref()` values in 1:1 `TOverlay` pixel space, and `Engine.ConfigGetFloat(name, floatRef)` reads float config variables (`floatRef.tofloat()`).
- **Dynamic keybinds & raw key capture** (see [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBAR-AND-DARKOVERLAY)):
  - `DarkUI.IsCommandBound(cmd)` and `DarkUI.DescribeKeyBinding(cmd)` inspect `user.bnd` bindings filtered to the active input device (KBM vs. gamepad), letting mods fall back to `IDarkOverlayHandler::HandleKey(ch, keycode)` (`DarkOverlay.SetKeyboardInputCapture(true)`) only when unbound and show live keybind prompts.
- **Overlay visibility, sizing, & reload state**:
  - Check `Quest.Get("HideInterface") != 0` in `DrawHUD()` to hide with the native HUD, measure text dynamically with `DarkOverlay.GetStringSize(text, wRef, hRef)` (`int_ref()`), read the active map via `Version.GetMap(str)`, and initialize reload-persistent flags with `if (!("g_..." in getroottable()))`.

---

## 3. Proton config paths & `user.bnd` bindings

Under Linux/Steam Proton, the active user configuration directory is stored in the
Steam compatdata prefix:

```text
/home/<username>/.local/share/Steam/steamapps/compatdata/4200960/pfx/drive_c/users/steamuser/Saved Games/Nightdive Studios/Thief Remastered/
  cam_mod.ini
  cam_user.cfg
  kexengine.cfg
  user.bnd
```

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
