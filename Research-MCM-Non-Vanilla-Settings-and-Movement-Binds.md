> [Home](Home) · [Configuration and Modding](Research#configuration-and-modding) · Non-Vanilla MCM Settings & Movement Binds

# Non-vanilla MCM settings & Thief 2 movement binds

Audit of every configuration setting and keybind exposed by **Mod Configuration
Menu (MCM)** (`ae-mcm.kpf` v1.5.1) **Engine Tweaks** that does not appear in the
vanilla *Thief: The Dark Project Remastered* menus (`base.kpf/menu/*.rml`),
alongside the Dark Engine movement command table in `Thief1Remastered.exe`.

| At a Glance | Details |
|---|---|
| **Category** | [Configuration and Modding](Research#configuration-and-modding) |
| **Verified Against** | `Thief1Remastered.exe`, `base.kpf` (`menu/*.rml`, `defaults/dark.bnd`), `mods/ae-mcm.kpf` (`mcm_registry.lua`, v1.5.1) |
| **Key Targets** | `cam_user.cfg` (32 settings), `user.bnd` (6 binds), `+walk`, `+runon`, `+creepon`, `+walkslow` |

---

## Vanilla menu overlap

Comparing `local/menu/lua/mcm_registry.lua` (`id = "engine_tweaks"`) against
`base.kpf` (`menu/options_game.rml`, `options_video.rml`,
`options_controls.rml`, `options_audio.rml`, `options_kbmbinds.rml`,
`options_padbinds.rml`, and `options_oummbinds.rml`) yields **43** configurable
entries in **Engine Tweaks**: **38** non-vanilla controls (**32** settings + **6**
keybinds) and **5** controls that also appear in vanilla Options menus:

| Control | Store / Command | Vanilla menu location | Reason kept in MCM |
| --- | --- | --- | --- |
| `inv_item_timeout` | `cam_user.cfg` | `menu/options_game.rml` | Grouped with `inv_status_height` / `inv_obj_height` HUD sizing |
| `fogging` | `cam_user.cfg` | `menu/options_video.rml` | Grouped with bloom and atmosphere options |
| `render_weather` | `cam_user.cfg` | `menu/options_video.rml` | Grouped with atmosphere options |
| `enhanced_sky` | `cam_user.cfg` | `menu/options_video.rml` | Grouped with atmosphere options |
| `+creepon` (`Walk`) | `user.bnd` | `menu/options_kbmbinds.rml`, `options_padbinds.rml`, `options_oummbinds.rml` | Paired next to `creepon` (toggle) and `+walkslow` / `+backslow` |

*(Hotfix #1 `1.1.2` / `1.1.7352.0` added the vanilla `sound_lowpass_filter` cvar to `base.kpf :: menu/options_audio.rml` lines 65–67 under `$options:lowPassFilter = "Low Pass Filter"`, shown when `snd_driver == 'kexsnd'` and registered at `0x14000e810` in `kexengine.cfg` with `CVF_ARCHIVE`, default `"0"`, range `0.0`–`1.0`.)*

---

## Settings in MCM not in vanilla menus (32 settings)

Unless noted otherwise, settings persist through `local/menu/lua/mcm_store.lua`
inside `kexengine.cfg` (`g_region`) and are re-applied to `cam_user.cfg` on
Main Menu startup.

| MCM Section | Label | Config Variable | Store | Default / Options or Range | Effect |
| --- | --- | --- | --- | --- | --- |
| Startup & Campaigns | Default Startup FM | `mcm_default_fm` | `kexengine.cfg` | `nil` (Last Played) / campaign / FM | Auto-selects the startup campaign or Fan Mission on next launch |
| Startup & Campaigns | Advanced: Show Config & Bind Details | `mcm_show_cfg_details` | `kexengine.cfg` | `0` (`0` / `1`) | Shows `(cam_user.cfg)` / `(user.bnd)` headers and the active footer config line |
| Startup & Campaigns | Always Show Mod Path Limit Banner | `mcm_show_modpath_status` | `kexengine.cfg` | `0` (`0` / `1`) | Keeps the pre-`1.1.2` `255`-character `mod_path` usage banner visible in MCM even below the warning threshold (limit fixed in Hotfix #1 `1.1.2`) |
| UI Scaling | Integer UI Scaling | `ui_scale_integral` | `cam_user.cfg` | `0` (`0` / `1`) | Snaps HUD scale to integer multiples; disable for fractional `ui_scale_factor` |
| UI Scaling | UI Scale Factor | `ui_scale_factor` | `cam_user.cfg` | `nil` (Auto) / `1.0`–`4.0` | Overrides HUD/UI scale multiplier |
| UI Scaling | UI Scale Multiples | `ui_scale_multiples_of` | `cam_user.cfg` | `nil` (Off) / `2`, `3`, `4` | Snaps UI scaling to multiples of the chosen integer factor |
| HUD & Inventory | Status HUD Height | `inv_status_height` | `cam_user.cfg` | `nil` (`0.06`) / `0`, `0.03`–`0.12` | Height of the HP shield and light gem HUD (`0` hides always-on HUD) |
| HUD & Inventory | Status HUD Margin | `inv_status_margin` | `cam_user.cfg` | `-0.008` / `0` to `-0.025` | Edge and vertical margin around the status HUD |
| HUD & Inventory | Item Icon Height | `inv_obj_height` | `cam_user.cfg` | `nil` / `0`, `0.08`–`0.18` | Height of equipped item and weapon overlay icons (`0` hides) |
| HUD & Inventory | Hide Crosshair with HUD | `mcm_hud_hide_reticule` | `cam_user.cfg` | `1` (`0` / `1`) | Also hides `reticule_enabled` when using MCM's Toggle HUD hotkey |
| Subtitles | Subtitle Font | `subtitles_font_name` | `cam_user.cfg` | `nil` (Vector) / `smalfont`, `textfont`, `fontaa12`–`20` | Overrides subtitle font resource |
| Subtitles | Show Subtitle Volume | `subtitles_show_volume` | `cam_user.cfg` | `1` (`0` / `1`) | Shows loudness indicator next to spoken subtitles |
| Subtitles | Fit Subtitle Box to Text | `subtitles_bg_textwidth` | `cam_user.cfg` | `0` (`0` / `1`) | Sizes subtitle background box to text width instead of full width |
| Subtitles | Max Bark Distance | `subtitles_max_dist_bark` | `cam_user.cfg` | `50` (`10`–`150`, step `10`) | Maximum range for displaying AI bark subtitles |
| Subtitles | Extra Subtitle Time | `subtitles_extra_time` | `cam_user.cfg` | `0` (`0`–`5000 ms`, step `250`) | Extra display duration after speech audio finishes |
| Subtitles | Max Subtitle Lines | `subtitles_max_count` | `cam_user.cfg` | `4` (`1`–`12`, step `1`) | Maximum simultaneous on-screen subtitle entries |
| Textures & Models | Texture Filtering | `tex_filter_mode` | `cam_user.cfg` | `16` (`0` Nearest, `1` Bilinear, `2` Trilinear, `4`/`8`/`16` Aniso) | Selects surface texture filtering / anisotropic level |
| Textures & Models | Lightmap Filtering | `lm_filter_mode` | `cam_user.cfg` | `1` (`0` Nearest, `1` Linear) | Switches between crisp unfiltered and smooth lightmaps |
| Textures & Models | Texture Mipmaps | `mipmap_mode` | `cam_user.cfg` | `1` (`0` / `1`) | Toggles mipmapping for world and object textures |
| Textures & Models | Lightmap Mipmaps | `lm_mipmap_mode` | `cam_user.cfg` | `0` (`0` / `1`) | Toggles mipmapping for surface lightmaps |
| Textures & Models | High-Detail Classic Models | `character_detail` | `cam_user.cfg` | `0` (`0` / `1`) | Enables higher-detail classic character meshes when Remastered Graphics is off |
| Atmosphere & Bloom | Bloom Scale | `bloomscale` | `cam_user.cfg` | `5.0` (`0.0`, `1.0`, `2.5`, `5.0`, `7.5`, `10.0`) | Post-process bloom intensity multiplier |
| Atmosphere & Bloom | Bloom Threshold | `bloom_threshold` | `cam_user.cfg` | `0.7` (`0.3`, `0.5`, `0.7`, `0.9`, `1.0`) | Brightness cutoff contributing to bloom |
| Atmosphere & Bloom | Bloom Saturation | `bloom_saturation` | `cam_user.cfg` | `0.7` (`0.0`, `0.3`, `0.5`, `0.7`, `1.0`) | Color saturation of the bloom pass |
| Frame Pacing & Physics | Min Frame Time | `slowframe` | `cam_user.cfg` | `nil` (Unset) / `1`, `2`, `4`, `8` ms | Caps frame pacing (`1` ms fixes >480 Hz monitors capped at 480 FPS) |
| Frame Pacing & Physics | Physics Interpolation | `phys_interpolate` | `cam_user.cfg` | `1` (`0` / `1`) | Interpolates motion between fixed physics ticks |
| Frame Pacing & Physics | Physics Tick Rate | `phys_freq` | `cam_user.cfg` | `60` (`30`, `60`, `120` Hz) | Sets fixed physics simulation rate |
| Movement & Physics | Jump Speed Boost | `jump_speed_boost` | `cam_user.cfg` | `nil` (`1.4`) / `1.05` (Thief 2), `1.0`, `1.2`, `1.4` | Forward jump boost factor (`1.05` suppresses Thief 1 bunnyhopping) |
| Movement & Physics | Enhanced Mantling | `new_mantle` | `cam_user.cfg` | `1` (`0` / `1`) | Toggles NewDark mantling behavior |
| Movement & Physics | Correct Rope Lengths | `force_correct_rope_lengths` | `cam_user.cfg` | `1` (`0` / `1`) | Matches physical rope/vine length to archetype geometry |
| Movement & Physics | Keep Corpse Physics | `ai_death_keep_phys` | `cam_user.cfg` | `0` (`0` = Thief 2 style, `1` = Thief 1) | Retains collision/physics on dead AI bodies |
| AI Tracing | Enhanced AI Body Trace | `enhanced_aidetect_trace` | `cam_user.cfg` | `1` (`0` / `1`) | Prevents AI from spotting bodies through closed doors |

---

## Keybinds in MCM not in vanilla menus (6 binds)

All MCM keybinds save directly to `user.bnd` using KEX's native `shock2_bind`
control.

| MCM Section | Label | Filter | `user.bnd` Command | Effect |
| --- | --- | --- | --- | --- |
| Movement Keybinds | Creep (Toggle) | `kbm` | `creepon` | Toggle creep modifier on or off (hold `+creepon` is in vanilla KBM binds) |
| Movement Keybinds | Creep Forward | `kbm` | `+walkslow` | Move forward directly at creep speed (`+forward 1`) |
| Movement Keybinds | Creep Backwards | `kbm` | `+backslow` | Move backwards directly at creep speed (`+forward -1`) |
| Utility Keybinds | Toggle HUD (KBM) | `kbm` | `set mcm_hud_toggle 1` | Toggles `inv_enabled` (and optionally crosshair) live via `ae-mcm.kpf` |
| Utility Keybinds | Toggle HUD (Gamepad) | `gamepad` | `set mcm_hud_toggle 1` | Gamepad equivalent of Toggle HUD |
| Utility Keybinds | Edit Console Command | `kbm` | `edit_command` | Opens the Dark Engine interactive command prompt |

---

## Thief 2-style movement controls (`Thief1Remastered.exe` & `defaults/dark.bnd`)

Inspection of `Thief1Remastered.exe` (`0xf6d800`–`0xf6f300`) confirms that all
classic NewDark movement aliases and modifiers are compiled into the binary,
even though `base.kpf/menu/options_kbmbinds.rml` exposes only the `*fast`
defaults plus `+creepon`:

| Hold command | Toggle command | Engine action | Vanilla `defaults/dark.bnd` binding | Exposed in vanilla UI? |
| --- | --- | --- | --- | --- |
| `+walkfast` | `walkfast` | `+forward 4` | `w`, `up`, `keypad_up` | Yes (`$bind:walkfast`) |
| `+walk` | `walk` | `+forward 2` | Unbound | No (`user.bnd` only) |
| `+walkslow` | `walkslow` | `+forward 1` | Unbound | No (MCM) |
| `+backfast` | `backfast` | `+forward -4` (`toggle -2`) | `s`, `down`, `keypad_center` | Yes (`$bind:backfast`) |
| `+back` | `back` | `+forward -2` | Unbound | No (`user.bnd` only) |
| `+backslow` | `backslow` | `+forward -1` | Unbound | No (MCM) |
| `+moveleftfast` | `moveleftfast` | `+sidestep -2` | `a`, `left`, `keypad_left` | Yes (`$bind:moveleftfast`) |
| `+moveleft` | `moveleft` | `+sidestep -1` | Unbound | No (`user.bnd` only) |
| `+moverightfast` | `moverightfast` | `+sidestep 2` | `d`, `right`, `keypad_right` | Yes (`$bind:moverightfast`) |
| `+moveright` | `moveright` | `+sidestep 1` | Unbound | No (`user.bnd` only) |
| `+runon` | `runon` | Run speed modifier | Unbound | No (`user.bnd` only) |
| `+creepon` | `creepon` | Creep modifier (`Walk` in UI) | `shift`, `keypad_enter` | Hold only (`+creepon`; toggle in MCM) |

### Thief 2 walk-by-default setup

1. Replace the default `*fast` directional binds in `user.bnd`:
   - Forward `W`: `+walk` (instead of `+walkfast`)
   - Optionally Back `S`: `+back`, Strafe Left `A`: `+moveleft`, Strafe Right `D`: `+moveright` (otherwise `S`/`A`/`D` stay at run speed)
2. Bind `+runon` (or `runon` for toggle) to `Shift` in `user.bnd`.
3. Bind **Creep (Hold)** (`+creepon`) to a separate key such as `C` (or `Left Ctrl` / `Alt`), either in `user.bnd` or under MCM **Engine Tweaks** → **Movement Keybinds** (alongside `creepon`, `+walkslow`, and `+backslow`). Note that vanilla `defaults/dark.bnd` binds `c` to `crouch` (toggle), so rebinding `C` to `+creepon` replaces toggle-crouch unless `crouch` is moved to another key.
4. Remove the leading `+` prefix (`runon`, `creepon`) for toggle behavior instead of hold behavior.

---

## See also

- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [Mods, KEX packaging, and config paths](Mods)
- [Subtitles, `.SUB` lookup tables, and `base.kpf` localization](Research-Subtitles-and-Localization)
