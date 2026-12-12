> [Home](Home) · [Configuration and Modding](Research#configuration-and-modding) · Config Stores & `.cfg` Mechanics

# Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics

Engine disassembly and script-runtime findings for configuration stores, why
console `set` changes do not write to `cam_user.cfg`, what RmlUi Lua and
Squirrel can read or persist at runtime, and how key HUD, subtitle, and
highlight `.cfg` variables behave in *Thief: The Dark Project Remastered*.

| At a Glance | Details |
|---|---|
| **Category** | [Configuration and Modding](Research#configuration-and-modding) |
| **Verified Against** | `Thief1Remastered.exe` (SHA-256 `6b15368b15c6a1309c4f10e050bd558e218072e7021e26f43415090ae036f31c`), `base.kpf` (`defaults/cam.cfg`, `cam_ext.cfg`, `dark.cfg`, `menu/main.rml`, `mods.rml`, `menu/lua/modscript.lua`, `mods.lua`, `gscript.lua`), `mods/thiefee.kpf` (`sq_scripts/libs/player.nut`, `reticule_handler.nut`) |
| **Key Targets** | `cam_user.cfg`, `kexengine.cfg`, `user.bnd`, `thief.save_config()`, `shock2_mods`, `0x140886b60`, `0x140ae927f` |

**Contents:** [Three config stores and `thief.save_config()`](#three-config-stores-and-thiefsave_config) · [Why console `set` does not persist to `cam_user.cfg`](#why-console-set-does-not-persist-to-cam_usercfg) · [RmlUi Lua config access, KEX cvars, and `modscript.lua`](#rmlui-lua-config-access-kex-cvars-and-modscriptlua) · [Verified `.cfg` variable behaviors & Squirrel config APIs](#verified-cfg-variable-behaviors--squirrel-config-apis) · [Dynamic mod discovery (`shock2_mods`), `.kpf` VFS mounting, and RmlUi `LoadDocument`](#dynamic-mod-discovery-shock2_mods-kpf-vfs-mounting-and-rmlui-loaddocument) · [See also](#see-also)

---

## Three config stores and `thief.save_config()`

Thief Remastered splits settings across three independent runtime stores, each
saved to its own file when `thief.save_config()` (`0x1402c17b0` -> `0x140294f60`)
runs:

1. **KEX cvar manager -> `kexengine.cfg`** (`0x140294f87` calls
   `WriteUserConfig`): writes registered KEX cvars flagged with `CVF_ARCHIVE`
   (`0x10`) using `seta <name> "<val>"\n`.
2. **Dark Engine config hash table (`0x141898dc0`) -> `cam_user.cfg`**
   (`0x140295023` calls `config_write_file("cam_user.cfg", filter_0x14049b7f0)`
   at `0x140947b70`): holds Dark Engine / NewDark `set` variables and
   `thief_options` graphics/HUD settings.
3. **`IInputBinder` (`0x141579b58`) -> `user.bnd`** (`0x1402950d7` calls
   `IInputBinder::SaveBndFile` on `"user:user.bnd"`): holds key bindings plus
   control and camera toggles (`climb_touch`, `auto_search`, `bow_zoom`,
   `goal_notify`, `auto_equip`, `joystick_*`, and `mouse_*`).

---

## Why console `set` does not persist to `cam_user.cfg`

Both Dark Engine's `set` command (`0x1404829b0`) and its KEX wrapper
(`0x140334e30`) update the in-memory table (`0x141898dc0`) through `config_set`
(`0x1409488e0` -> `0x140947270`), and then immediately overwrite the entry's
priority field `[entry + 0x1c]` with `0` (`0x140482a94` and `0x140334fb1`):

```text
mov DWORD PTR [rcx+0x1c], 0x0
```

When `thief.save_config()` later calls `config_write_file` (`0x140947b70`), both
its in-place update loop (`0x1409480f2`) and its new-variable append loop
(`0x140948406`) skip every entry whose `priority` (`[rdi + 0x1c]`) is `0` or
`-1`. In addition, the `cam_user.cfg` filter `filter_0x14049b7f0` (`0x14049b7f0`)
checks `[entry + 0x20]` (`origin_filename`) and only allows appending variables
whose origin is `NULL` or matches the target filename (`"cam_user.cfg"`).

By contrast, native `thief_options` setters (such as `0x1402c26e0` for
`inv_item_timeout`, `0x1402c28f0` for `reticule_enabled`, and `0x1402c0374`–
`0x1402c0a78`) call `config_set` without zeroing priority, so those native
options persist into `cam_user.cfg`. Any arbitrary Dark Engine variable modified
via `kex.execute("set ...")` or the in-game console stays active in memory only
for the current session.

---

## RmlUi Lua config access, KEX cvars, and `modscript.lua`

### Lua sandbox and command contexts

- **`loadedlibs` (`0x140da30b0`)**: RmlUi Lua opens `_G`, `package`,
  `coroutine`, `table`, `string`, `math`, `utf8`, and `debug`. File and process
  libraries (`io`, `os`) are omitted, so menu Lua scripts cannot write
  `cam_user.cfg` directly.
- **`HK_ALL` vs mission-only commands**: `set`, `unset`, `eval`, `ifdef`, and
  `ifndef` carry `ctx = 0xffffffff` and run via `kex.execute(...)` as early as
  the Main Menu. `quest_create` carries `ctx = 0x6` (`0x1404579f0`) and does not
  run at the Main Menu before a mission loads.

### Reading live Dark Engine config from RmlUi Lua

Most `thief_options` data-model getters (for `joystick_*`, `mouse_*`,
`auto_equip`, and `climb_touch`) read `IInputBinder` (`0x141579b58`) or clamp
their output. Three numeric `thief_options` getters read directly from
`config_get_int` / `config_get_float` (`0x140948980` on `0x141898dc0`) without
clamping and can be probed from an RmlUi document after updating the context:

| Binding | VA | Type | Fallback default when undefined |
|---|---|---|---|
| `bob_factor` | `0x1402c2530` | `float` (`0x66`) | `1.0` |
| `fov` | `0x1402c2640` | `float` (`0x66`) / `double` | `90.0` (when undefined or `<= 0`) |
| `inv_item_timeout` | `0x1402c2740` | `int32` (`0x69`) | `1` (ms / int; writes directly from `[rsp+0x40]`) |

### Persisting data through KEX cvars (`kexengine.cfg`)

- `kex.cvar_get` (`0x1401e0020`, string branch `0x1401e028f`) and `kex.cvar_set`
  (`0x1401e0370`, string branch `0x1401e05bc`) read and write registered KEX
  cvars from RmlUi Lua. Console `seta` (`0x14013f970`) only updates cvars that
  are already registered and flagged `CVF_ARCHIVE` (`0x10`).
- `WriteUserConfig` (`0x1401b766f`–`0x1401b78c9`) checks `0x1401428b0` (requiring
  the value string plus overhead `<= 0x400`, `1024` bytes) and formats each
  `seta {} "{}"\n` line into a `1023`-byte (`0x3ff`) buffer at `0x1401b7893`.
- Eight string cvars (flag bit `0x08`) are registered via `0x140142c30` in
  `Thief1Remastered.exe`:

| Cvar | Flags | Default | Role / binary consumers |
|---|---|---|---|
| `g_language` | `0x18` | `""` | Active UI/text localization language |
| `con_consoleKey` | `0x18` | `"backquote"` | Console toggle key |
| `r_gamepadStyle` | `0x818` | `"detect"` | Prompt icon style (`detect`, etc.) |
| `g_region` | `0x18` | `""` | Locale override (`0x1419c6690`), read only at `0x1402b7d0e` -> `0x1401b1b80` for save-slot timestamp formatting; non-locale strings fail validation in `0x14016ebd0` and fall back to `"en-US"` (`0x1401b1c76`) |
| `r_rhirenderfamily` | `0x18` | `"vulkan"` | Graphics API backend |
| `snd_device` | `0x18` | `""` | Audio device (`openal` / `kexsnd`) |
| `snd_voice_language` | `0x18` | `""` | Voice audio language folder |
| `kf_basepath` | `0x8` | `""` | Base search path (not archived) |

### Main Menu startup hook (`modscript.lua`)

Three vanilla UI templates in `base.kpf` (`menu/main.rml`, `menu/main_extras.rml`, and `menu/tpl_dialog.rml`) include `<script src="lua/modscript.lua"></script>` (vanilla stub: `-- Mods can override this file`) automatically on startup. Menu `.rml` and `.lua` files load strictly through the KEX VFS, so loose files in `res/menu/` do not override menus; overrides require `-local` with `<game_dir>/local/menu/` or a KEX archive hook.

Overriding `local/menu/lua/modscript.lua` lets a menu mod restore saved `set` / `unset` overrides into `0x141898dc0` once per boot or wrap `main.on_load` to inject custom menu links before any mission opens. However, Fan Missions (such as *The Tarnished Mirror* and *The Black Parade*) can bundle their own `lua/modscript.lua` and shadow `local/menu/lua/modscript.lua`, so menu mods should load a dedicated script (for example `local/menu/lua/mcm_store.lua`) from `local/menu/main.rml` after `modscript.lua`.

### Verified RmlUi Lua bindings, polling, and save slots

*(Initial catalog and menu-polling findings by **Harbringer2207** in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop); binding strings and save-slot formatter locally verified in `Thief1Remastered.exe` `1.1.7314`.)*

- **Standard Lua environment**: `require`, `dofile`, and `loadfile` are enabled (relative paths resolve against the game working directory), while `io` and `os` are `nil`. `doc:CreateElement` returns an owning pointer, so scripts must keep and use the element handle returned by `InsertBefore` / `AppendChild`. Lua runtime errors are written to `kexengine.log` as `[rmlui] WARN` with a traceback.
- **Verified `kex.*` bindings**: `animate`, `close_dialog`, `close_menu`, `cvar_get`, `cvar_set`, `execute`, `get_document_from_top`, `get_document_path`, `get_document_stack_depth`, `push_menu`, `reload_all_documents`, `right_mouse_back`.
- **Verified `thief.*` bindings**: `continue`, `delete_game`, `end_game`, `get_selected_slot`, `load_game(slot)`, `loadout_play`, `refresh_objectives`, `refresh_save_slots`, `refresh_stats`, `restart_diff`, `save_config`, `save_game`, `set_selected_slot`, `start_game(mission, difficulty, startingLoot)`.
- **Menu tick polling (`onanimationend`)**: Alternating two CSS keyframe animations via `onanimationend` provides an approximate 4 Hz tick timer inside an RmlUi page.
- **Unbounded save slot formatter (`0x14042db00`)**: Slot `15` (`0xf`) maps to `"user:/saves/quick.sav"` (`0x140cb8dc0`), while any other integer slot `N` formats `"%s/game%04d.sav"` (`0x140cb8de0`) under `"user:/saves"` (`0x140cb8db0`) with no upper-bound check. Calling `thief.load_game(20)` loads `saves/game0020.sav` outside the 16 visible UI save slots.

---

## Verified `.cfg` variable behaviors & Squirrel config APIs

- **Bare-flag boolean checks (`config_is_defined`, `0x140949080`)**: reads the
  string value (`0x1409490dc` / `0x1409490fb`) and returns `false` only when
  missing or equal to `"0"` (`0x140949108`–`0x140949114`). Any other value,
  including an empty string `""` produced by bare flags in
  `base.kpf :: defaults/cam_ext.cfg` (such as `new_mantle` and
  `subtitles_show_volume`), evaluates to `true`.
  - `subtitles_bg_textwidth` (`0x1404b935c`), `subtitles_show_volume`
    (`0x1404b926e`), `new_mantle` (`0x140513b6e`), and `postprocess`
    (`0x140297619`) all use `0x140949080`.
- **Subtitle formatting**: `subtitles_font_name` (`0x1404b7cad` via
  `0x140948bb0`) and `subtitles_bg_textwidth` (`0x1404b935c` via `0x140949080`)
  read from `0x141898dc0`.
- **HUD visibility (`inv_enabled`) vs init-only size vars**:
  - `inv_status_height` (`0x1404227db`) and `inv_obj_height` (`0x140422772`) are
    read during HUD initialization, whereas `inv_enabled` (`0x14042296c`) is
    checked every frame inside `inv_render` (`0x140422950`).
  - When `inv_enabled == 0`, `inv_render` branches at `0x14042298e` straight to
    `0x140422dfc`, skipping both `IDarkOverlayHandler::DrawHUD` (`0x140422d9a`)
    and `IDarkOverlayHandler::DrawTOverlay` (`0x140422df2`). Any mod that needs
    code to keep running while the HUD is hidden must use a simulation-loop
    `SqRootScript` (e.g., `SetOneShotTimer` / `OnTimer` attached via
    `gamesys.dml` `+MetaProp "Avatar" ...`) rather than relying only on
    `DrawHUD()`.
  - `reticule_enabled` (`0x1402c2974`) is polled on frame updates by
    `mods/thiefee.kpf :: sq_scripts/libs/player.nut` (`ConfigSubscribe`) and
    consumed in `reticule_handler.nut`.
- **Interact (frob) highlight (`highlight_level`)**:
  - `highlight_level` (`base.kpf :: defaults/dark.cfg` has `;highlight_level 23`)
    is read once during initialization at `0x140579eb0`, divided by `100.0`
    (`0x140dac9e0`), and written to `0x140f7e498` (binary default `0.35`).
  - On every frame while focusing a frobbable object (`0x14f723094 != 0`),
    `0x14044c18a`–`0x14044c1de` overwrites `0x140f7e498` with a hardcoded fade
    from `0.21` (`0x140dac0b0`) to `0.47` (`0x140dac158`) over `129.0` ms
    (`0x140daccf0`), which the object renderer copies at `0x14055de9a`. No
    config variable or console command disables interact highlighting.
- **Squirrel config API behavior**:
  - `Engine.ConfigIsDefined` (`0x14031f260` -> `0x14038ed50`) checks raw
    hash-table membership in `0x141898dc0` (returning `true` even when the value
    is `"0"`, unlike `0x140949080`).
  - `Engine.ConfigGetInt` (`0x14031f360` -> `0x14038eda0`) expects an `int_ref`
    out-parameter and returns a boolean (`true` if present) rather than the
    integer value.

---

## Dynamic mod discovery (`shock2_mods`), `.kpf` VFS mounting, and RmlUi `LoadDocument`

### `.kpf` VFS mount prefix (`mods/<slug>/`)

- When the mod loader mounts enabled archives from `mods/` (`0x1404a38f5`–`0x1404a391e`),
  `kexPakFileLocal::LoadZipFile` (`0x14007d830`) copies the configured mount prefix into
  the archive's `mountPoint` buffer at `[archive + 0x20c]` via `0x14007d020` (appending
  `'/'` if missing) and prepends `mods/<slug>/` to every indexed entry path in the archive
  (`0x14007e0d6`–`0x14007e1db`).
- Because of that `mods/<slug>/` prefix, two `.kpf` archives with the same internal relative
  path do not collide under `mods/<slug>/<file>`, whereas RmlUi Lua's `require` searcher
  uses the hardcoded pattern `"luamod/{}.lua"` (`0x1401d95d4`, `kexRml.cpp`), which searches
  `local/luamod/` or unprefixed archives rather than `mods/<slug>/`. Clearing
  `package.loaded[name]` before calling `require` allows Lua modules to re-execute across
  repeated RmlUi document opens.

### Probing enabled mods via `shock2_mods`

- `RmlMods.cpp` exposes the `shock2_mods` data model (`installed_mods`, used by
  `base.kpf :: menu/mods.rml`), populated by `BuildModsList` (`0x14028cd00`). Each element
  exposes `name` (such as `"kpf:/mods/<slug>"` or `"*kpf:/mods/<slug>"`), `displayName`,
  and `enabled` (`setne al` from `name[0] != '*'` at `0x14028d72e`–`0x14028d734`).
- Calling `shock2.mods_enable("")` (`0x140292dd0`–`0x140292eb1`) finds no matching mod name
  (making no config changes) and calls `BuildModsList()` at `0x140292ea0`, refreshing
  `shock2_mods` synchronously. An RmlUi Lua menu can inject a hidden `data-model="shock2_mods"`
  DOM snippet (`data-for="installed_mods"`), call `rmlui.contexts.main:Update()`, and read
  the live enabled mod list.

### Loading self-contained manifests with `LoadDocument` / `UnloadDocument`

- `rmlui.contexts.main` exposes `LoadDocument(path)` and `UnloadDocument(doc)` to RmlUi Lua.
- Iterating enabled `.kpf` slugs `<slug>` and calling
  `rmlui.contexts.main:LoadDocument("mods/" .. slug .. "/mcm.rml")` executes any inline or
  `<script src="...">` script inside that archive's `mcm.rml` in the shared RmlUi Lua state,
  after which `rmlui.contexts.main:UnloadDocument(doc)` frees the temporary document cleanly.

### Re-entrant `rmlui.contexts.main:Update()` & freed-document UAF hazards

- `Rml::Context::Update()` (`0x1401e367c` -> `0x140828ab0`) walks the active
  document element trees (`0x140831870` -> `0x140831940`) and dispatches
  animation completion handlers (`onanimationend`, such as `dialog_saving.rml`'s
  `delay` animation) synchronously during the pass, as well as queued frame
  events from other active documents in the context.
- **Re-entrant `onanimationend` DOM mutation (`0x140886b60`)**: Mutating the
  DOM (`AppendChild` / `RemoveChild`) and calling `rmlui.contexts.main:Update()`
  re-entrantly from inside `onanimationend` (or from an `onshow` fired
  synchronously by `gscript.pop_sim()` inside `onanimationend`) frees elements
  while the outer `Rml::Element::Update` loop still holds pointers to them,
  crashing on unwind in `Rml::ElementStyle::UpdateDefinition` (`0x140886b60`,
  virtual call at `0x140886b85` jumping to freed heap memory, verified in
  `Thief1Remastered.exe` `1.1.7314`).
- **Queued document pop during `Update()` (`0x140ae927f`)**: When a background
  document (such as `sim_map.rml`) calls `gscript.pop_sim()` inside an event
  drained by `rmlui.contexts.main:Update()`, the engine frees the active menu
  document tree immediately; any subsequent write to an element property (such
  as setting `inner_rml` at `0x140ae927f`) crashes with a use-after-free unless
  the script checks `kex.get_document_stack_depth()` and
  `kex.get_document_path()` after `Update()` and exits early if the document
  changed or was popped.
- **Mitigation**: Keep `rmlui.contexts.main:Update()` probes strictly inside
  user-input or top-level menu-open callbacks (`onshow` outside `Update`,
  `onclick`, `onkeydown`), cache the result, guard against re-entry during
  `onanimationend` and `gscript.pop_sim()`, and re-check the active document
  stack right after calling `Update()`.

---

## See also

- [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading)
- [Mods, KEX packaging, and config paths](Mods)
- [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-Non-Vanilla-Settings-and-Movement-Binds)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
