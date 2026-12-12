> [Home](Home) · [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) · HUD, cHPBar & DarkOverlay

# HUD status bars, cHPBar, and DarkOverlay

Engine disassembly and asset notes covering why `hide_maxed_hpbar` is missing in
*Thief: The Dark Project Remastered*, how the native `cHPBar` and `cStatusBar`
renderer lay out the health bar, and how `DarkOverlay` / `TOverlay` behave in
the KEX Squirrel runtime.

| At a Glance | Details |
|---|---|
| **Category** | [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) |
| **Verified Against** | `Thief1Remastered.exe` (SHA-256 `6b15368b15c6a1309c4f10e050bd558e218072e7021e26f43415090ae036f31c`), `base.kpf` (`defaults/dark.cfg`, `cam.cfg`, `cam_ext.cfg`), `thief.kpf` (`obj/shield2.bin`, `shield.GIF`, `mercury.bin`), `thiefee.kpf` / `mods/thiefee.kpf`, `ae_dn.kpf` |
| **Key Targets** | `cHPBar`, `cStatusBar`, `shield2.bin`, `DarkOverlay`, `TOverlay`, `DarkUI` |

**Contents:** [Status of `hide_maxed_hpbar` in KexDark](#status-of-hide_maxed_hpbar-in-kexdark) · [Vanilla `cHPBar` geometry, rendering, and `shield2.bin`](#vanilla-chpbar-geometry-rendering-and-shield2bin) · [`DarkOverlay` / `TOverlay` and Squirrel runtime findings](#darkoverlay--toverlay-and-squirrel-runtime-findings) · [Modding implications](#modding-implications) · [Notes & open verification](#notes--open-verification) · [See also](#see-also)

---

## Status of `hide_maxed_hpbar` in KexDark

No `hide_maxed_hpbar` string, console command, or `.cfg` variable exists in
`Thief1Remastered.exe`. Running `hide_maxed_hpbar` in the `Shift + ;` console
fails because the command and variable were omitted from the KexDark port.

Inside `cStatusBar::Update` (`0x1404309e0`), the engine still retains the
auto-hide flag check (`flags & 0x8`) at `0x140430a0b`–`0x140430a2e`: when bit
`0x8` is set, the update interval has elapsed, and `m_val == m_max`, `Update`
skips redrawing and hides the bar. However, `cHPBar`'s static descriptor
hardcodes `flags = 0x01` (with bit `0x8` cleared), whereas `cAirBar` sets bit
`0x8`:

| Class | Instance VA | VTable VA | `sStatusBarDesc` VA | Static ctor | `flags` | Color | `tolerance` | `update_period` |
|---|---|---|---|---|---|---|---|---|
| `cHPBar` | `0x1414b3170` | `0x140cb8370` | `0x140f53c30` | `0x140018ae0` | `0x01` | `0x010000ff` | `0` | `100` ms (`0x64`) |
| `cAirBar` | `0x1414b31f0` | `0x140cb8358` | `0x140f53c18` | `0x140018b60` | `0x0d` (`0x1 \| 0x4 \| 0x8`) | `0x01ff0000` | `500` ms (`0x1f4`) | `1000` ms (`0x3e8`) |

### `cHPBar` config variables are read once

`cHPBar::Init` (`0x140421340`) checks `m_inited` at `[cHPBar + 0x74]`
(`0x1414b31e4`). When `m_inited == 0`, it sets it to `1` and reads
`hpbar_spin`, `hpbar_model`, `hpbar_ang`, and `hpbar_zoom`. No code path resets
`m_inited` during a session, so editing those variables at runtime has no effect
without restarting or reloading before initialization.

---

## Vanilla `cHPBar` geometry, rendering, and `shield2.bin`

The HUD status-bar renderer (`0x140422950`) checks `inv_enabled` (`0x140f53bc4`,
default `1`) at `0x14042297f`. Setting `inv_enabled 0` jumps to `0x140422dfc`
and hides `cHPBar`, `cAirBar`, the light gem, inventory slots, and both
`IDarkOverlayHandler::DrawHUD` (`0x140422d9a`) and
`IDarkOverlayHandler::DrawTOverlay` (`0x140422df2`) together (see
[Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)).

### Screen geometry

1. **Vertical bounds (`0x1404229ff`–`0x140422a5a`)**:
   - Reads `inv_status_margin` (`0x140f53bc0`, binary default `0.0020833334`,
     overridden to `-0.008` in `base.kpf :: defaults/dark.cfg`) and
     `inv_status_height` (`0x140f53bc8`, binary default `0.06`).
   - `bottom = min(canvas_h - 1, int((1.0 - inv_status_margin) * canvas_h))`
   - `top = bottom - int(canvas_h * inv_status_height)`
2. **Horizontal bounds (`0x140421b10`–`0x140421baa`)**:
   - Clamps effective width to a `16:9` aspect ratio (`0x140dac790` =
     `1.77777779`): `eff_w = min(canvas_w, int(canvas_h * 16.0 / 9.0))`,
     centered with `x_off = (canvas_w - eff_w) / 2`.
   - `cHPBar` spans `left = x_off + int(eff_w / 640)` to
     `right = x_off + int(eff_w * 275 / 640)`.
   - The light gem occupies `275..365` / `640` (`0x113` and `0x16d` at
     `0x140422a7b`–`0x140422a84`). On an `853x480` scaled HUD canvas (`90x28`
     lightgem rect at `(381, 451)`), the actual Remastered glowing crystal
     window inside the bezel was measured at `x = 15.5..70.5`, `y = 6.5..19.8`
     (`x = 39..177`, `y = 19..56` in the `226x80` `ND-lightgem.dds` tile).
3. **Shield slots & brightness (`cHPBar::Draw`, `0x1404214a0`–`0x140421804`)**:
   - Skips drawing if `m_val <= 0` (`0x1404214bc`); `cStatusBar::Update` clamps
     `m_val <= m_max` (`0x140430aa3`).
   - Each slot is square (`slot_w = bottom - top`), with `avail_w = (right - left) - slot_w` and `denom = max(1, m_max - 1)`:
     - `x_i = left + (i * avail_w) / denom` for `i` in `0 .. m_val - 1`
   - Left-to-right brightness ramp (`0x1404216cf`, `0x140dac560` = `0.5`):
     - `brightness_i = 0.5 + 0.5 * (i + 1) / m_val`

### `obj/shield2.bin` exclusivity and LGMD layout

The static constructor (`0x140018b2f`) initializes `cHPBar`'s default model name
at `0x1414b31cc` (`+0x5c`) to `"shield2"`. Scanning all `.gam`, `.mis`, `.cfg`,
and `.str` entries in `thief.kpf`, `thiefee.kpf`, and `base.kpf` confirms
`shield2` is not referenced by any world or mission object.

- **Classic `thief.kpf :: obj/shield2.bin`**: `1011` bytes, `LGMD` v3,
  `10` polygons, `11` vertices, `1` subobject (`COMBINE`), `1` material
  (`shield.gif`, `32x64` in `thief.kpf :: obj/txt/shield.GIF`).
- **Remastered `mods/thiefee.kpf :: obj/shield2.bin`**: `3599` bytes, `LGMD` v4,
  `38` vertices, referencing `ND-shield.psd` (resolved to
  `obj/txt16/ND-shield.dds`, `64x128` `DX10`), paired with `obj/shield2.txt`
  sidecar bounds.
- **Solid-color `MD_MAT_COLOR` LGMD v3 convention** (verified against
  `thief.kpf :: obj/mercury.bin`):
  - Material `type = 1` (`MD_MAT_COLOR`, no external texture), `uv_bytes = 0`.
  - Polygon `type = 0x59` (`nv = 3`) uses `24` bytes (`12 + 4 * nv`, no UV
    indices), followed by an `MD_NODE_RAW` (`type = 4`) BSP leaf node listing
    `u16` polygon byte offsets.
- **KEX depth-buffered `LGMD` v4 polygon layout**: Because the KEX renderer uses a depth buffer, Nightdive's `ThiefEE` exporter and **Harbringer2207**'s [`tools/darkbin.py`](https://github.com/IanGleeson/taffer-thief-mods) write flat (unsorted) polygon lists per sub-object in `LGMD` v4 models rather than BSP trees.

---

## `DarkOverlay` / `TOverlay` and Squirrel runtime findings

Squirrel scripts registered via `DarkOverlay.AddHandler(handler)` can receive
both `DrawHUD()` and `DrawTOverlay()` callbacks, which gate rendering APIs
differently:

| API | Allowed in `DrawHUD()` | Allowed in `DrawTOverlay()` | Notes / VA |
|---|---|---|---|
| `DrawBitmap`, `DrawSubBitmap`, `DrawString`, `DrawLine` | Yes (`[0x14f720990] == 1`) | No (unless `0x140f64704 != -1`) | `DrawBitmap` internal at `0x140451030` |
| `DrawTOverlayItem(handle)` | **No** (`[0x14f721c68] == 0`) | Yes (`[0x14f721c68] == 1`) | `0x1404519a0`; `DrawTOverlay` called from HUD pass at `0x140422df2` |

### Key `TOverlay` and `Engine` behaviors

- **Per-frame visibility**: `DrawTOverlay` (`0x140451a00`) clears each drawn
  item's active flag (`[rbx] = 0` at `0x140451b3a`) after rendering. Any
  overlay handle not passed to `DrawTOverlayItem(handle)` during a frame stays
  hidden on that frame without destroying or recreating the handle.
- **Handle pool cap & reload persistence**: `CreateTOverlayItem` (`0x140450680`) enforces a fixed maximum of `64` (`0x40`) concurrent items (`0x140450698`). As noted by **Harbringer2207** ([taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods)), `TOverlay` handles outlive Squirrel script resets across save loads and mission changes, leaking slots until explicitly freed via `DarkOverlay.DestroyTOverlayItem(h)`.
- **Per-frame `TOverlay` draw limit (~12–15 layers)**: Only roughly `12`–`15` `TOverlay` layers render in a single frame; layers past that limit are dropped without logging an error ([taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods)). Group multi-icon HUD elements (such as a weapon wheel ring) into composite bitmaps when needed.
- **`BeginTOverlayUpdate` ordering & skipped-frame raw flash**: As measured in-game by **Harbringer2207** ([taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods)), `BeginTOverlayUpdate` only succeeds inside `DrawTOverlay()` **before** any `DrawTOverlayItem` call on that frame (calling it elsewhere fails, and redrawing after drawing breaks the pass). In addition, a scaled `TOverlay` layer omitted for one or more frames and later redrawn flashes once at its unscaled raw bitmap size; keep active layers drawn every frame (moved offscreen with `alpha = 0` when hidden).
- **World-to-screen projection & `DrawLine` / 4K icon limits**: World-to-screen projection only works inside `DrawHUD()`, whereas scaled `TOverlay` layers must draw inside `DrawTOverlay()` ([taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods)). `DrawLine` draws 1-pixel hairlines on integer canvas units with no filled shapes, `DrawHUD()` keeps running while paused ([taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop)), and high-resolution PNG icons with `.mtl` `"ui_scale <w> <h>"` render cleanly at 4K.
- **`ShockOverlay` crash**: The `ShockOverlay` Squirrel table binding exists in `Thief1Remastered.exe`, yet calling `ShockOverlay` functions from Squirrel crashes the game ([taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods)).
- **Canvas coordinates**: `TOverlay` scale/offset globals
  (`0x140f8ae20`–`0x140f8ae30`) are `(1.0, 0.0, 0.0, 1.0, 1.0)`, matching 1:1
  canvas pixels returned by `Engine.GetCanvasSize(wRef, hRef)` (`0x1402e53a0`,
  expects two `int_ref()` arguments).
- **`DarkOverlay.CreateTOverlayItemFromBitmap(x, y, alpha, bm, trans_bg)`**
  (`0x1403121c0` -> `0x140450b40`): takes 5 Squirrel arguments, allocates a
  32-bit `BMT_FLAT32` (`0xa`) GPU texture, clears alpha to `0` when
  `trans_bg != 0` (`0x14045092d`), and sets `BMF_TRANS | BMF_POW2` (`0x62c`) on
  power-of-two dimensions (`0x1404508a3`–`0x1404508c1`). Because `gr_bitmap`
  (`0x1404509ae`) does not preserve per-pixel PNG alpha into that copy buffer,
  passing `trans_bg != 0` with a 32-bit RGBA PNG renders invisible; use
  `DrawBitmap` in `DrawHUD()` with a companion `.mtl` (`ui_scale <w> <h>`) for
  transparent RGBA PNG HUD sprites, and reserve `TOverlay` (`trans_bg = false`)
  for opaque panels or scrims using uniform `UpdateTOverlayAlpha`.
- **`DarkOverlay.GetBitmap(name, path = "intrface\\")`**
  (`0x140310df0` -> `0x14044fff0`): binds `"Image"` (`0x140c6a660`) resources
  via `IResMan::Bind`. The `Image` resource factory table (file offset
  `0xf8a470`) supports `.pcx`, `.tga`, `.cel`, `.gif`, `.bmp`, `.png`, and `.dds`.
- **`Engine.ConfigGetFloat(name, float_ref)`** (`0x1402e4af0`): returns a
  boolean (`true` if defined as a float), matching `Engine.ConfigGetInt`
  (`0x1402e48b0`), using `float_ref.tofloat()` and `int_ref.tointeger()`.
- **Do not call `DarkOverlay.RemoveHandler(...)` inside `DrawHUD()`**
  (verified in `Thief1Remastered.exe` `1.1.7314`): the HUD pass (`0x140422d9a`
  -> `0x1402d6cad` -> `0x1402d5c40`) traverses the registered
  `IDarkOverlayHandler` linked list recursively (`0x1402d5c4a`–`0x1402d5c53`)
  and invokes `"DrawHUD"` (`0x140c83a18`) via `0x1402d57d0` while unwinding,
  keeping raw node pointers (`rbx`) on the C++ call stack for every outer
  handler. Calling `DarkOverlay.RemoveHandler(...)` on another handler (or on
  the currently executing handler) from inside `DrawHUD()` unlinks and
  releases its `SQInstance` while an enclosing recursive frame still points
  to it; unwinding to that frame dereferences a null `_class` pointer at
  `0x1409f7554` (`mov 0x30(%rcx), %rcx`, access violation reading
  `0x0000000000000030`). Call `DarkOverlay.RemoveHandler(...)` only at
  top-level script load/reload, and use a shared Squirrel boolean flag to
  pause or disable a handler at runtime.

### Keyboard capture, `DarkUI` keybinds, and overlay helpers

- **Raw keyboard capture (`IDarkOverlayHandler::HandleKey(ch, keycode)`)**
  (observed in Kinboat's `achievement_ui_tracker.nut`):
  - Calling `DarkOverlay.SetKeyboardInputCapture(true)` inside `DrawHUD()`
    enables raw keyboard callbacks to `HandleKey(ch, keycode)`.
  - Special/function keys OR `0x800` with the scancode (for example,
    `F10 = 0x844`), key-down is tested with `(keycode & KB_FLAG_DOWN) != 0`, and
    returning `true` consumes the key. Tracking `m_sawKeyDown` provides a
    release-event fallback if key-down events are absent.
  - When disabling a fallback keybind, stop calling `SetKeyboardInputCapture(true)`
    and return `false` from `HandleKey` rather than calling
    `SetKeyboardInputCapture(false)`, which could disrupt other overlay mods.
- **`DarkUI.IsCommandBound(cmd)` & `DarkUI.DescribeKeyBinding(cmd)`**
  (verified in `Thief1Remastered.exe` and `mods/t1fixed.kpf :: sq_scripts/TutorialScripts.nut`):
  - `DarkUI.IsCommandBound(cmd)` (`0x14030d330` -> `cDarkUISrv::IsCommandBound`
    `0x140452640`): takes one `user.bnd` command string (including multi-word
    commands such as `"inv_toggle_select sword"` or `"set aut_toggle 1"`) and
    returns a Squirrel `bool` (`OT_BOOL`).
  - `DarkUI.DescribeKeyBinding(cmd)` (`0x14030d4c0` -> `cDarkUISrv::DescribeKeyBinding`
    `0x1404526d0`): collects up to `16` bound controls, wraps each formatted
    control name in `[` and `]` (`0x140c20fe8` / `0x140c081d4`), joins multiple
    bindings with `intrface/english/MISC.STR :: between_key_bindings` (`" or "`),
    and returns `""` when unbound.
  - Both route through `0x1404245d0`, which queries `IInputBinder`
    (`0x141579b58`) and filters `"joy*"` vs. keyboard/mouse controls against the
    last active input device timestamps (`0x1414aa7e8` vs.
    `max(0x1414aa7f8, 0x1414aa800)`). This allows a single dynamic keybind with
    automatic fallback and device-aware HUD prompts.
- **Overlay layout & environment helpers** (observed in `achievement_ui_tracker.nut`):
  - `Quest.Get("HideInterface") != 0` indicates the native HUD is hidden.
  - `DarkOverlay.GetStringSize(text, wRef, hRef)` fills two `int_ref()` values
    for dynamic line-height and column-width calculations across resolutions and
    UI scales.
  - `Version.GetMap(strRef)` populates a `string()` with the current `.mis`
    filename (e.g., `"miss2.mis"`).
  - `if (!("g_..." in getroottable()))` initializes lightweight global state
    (such as overlay visibility) that survives mission and script reloads.

---

## Modding implications

Because `cHPBar` cannot be toggled dynamically via config vars at runtime and
`inv_enabled 0` hides the light gem as well, a standalone `.kpf` mod can emulate
`hide_maxed_hpbar` without modifying `Thief1Remastered.exe` by:

1. Overriding `obj/shield2.bin` (ordered above `mods/thiefee.kpf`) with a
   minimal degenerate LGMD v3 mesh (`MD_MAT_COLOR`, zero-area triangle) so the
   native 3D `cHPBar` renders zero pixels while `cAirBar` and the light gem stay
   untouched.
2. Implementing `IDarkOverlayHandler.DrawTOverlay()` in Squirrel to draw
   replacement shield sprites using the vanilla `cHPBar` geometry only when
   `HitPoints` is below the configured threshold.

---

## Notes & open verification

- Live in-game Vulkan/Proton rendering of the degenerate `MD_MAT_COLOR`
  `obj/shield2.bin` override and `DrawTOverlay` shield sprite positioning across
  resolutions and mission transitions still requires direct playtesting.

---

## See also

- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [Dormant multiplayer stack, New Sky, and engine bugs](Research-Dormant-Multiplayer-and-Engine-Bugs)
- [First-person camera, vertical pitch, and head-offset mechanics](Research-First-Person-Camera-and-Pitch)
- [Mods, KEX packaging, and config paths](Mods)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
