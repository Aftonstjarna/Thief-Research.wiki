> [Home](Home) · [Configuration and Modding](Research#configuration-and-modding) · FM Overrides & Mod Loading

# FM overrides, mod loading order, and `uber_mod_path`

Reference for how *Thief: The Dark Project Remastered* (`Thief1Remastered.exe`) mounts `.kpf` archives, orders asset search paths, handles Fan Mission (FM) overrides, and resolves `$kexlang` localization directories.

| At a Glance | Details |
|---|---|
| **Category** | [Configuration and Modding](Research#configuration-and-modding) |
| **Verified Against** | `Thief1Remastered.exe` (Steam & GOG `1.1.7352.0`), `base.kpf`, `cam_mod.ini` |
| **Key Targets** | `BuildModPaths` (`0x1404a34fb`), `MountAllMods`, `thief.start_game` (`0x1402adae0`), `uber_mod_path`, `mod_path`, `fm.cfg` (`starting_mission`, `mission_map`), `campaigninfo.json`, `modinfo.json` |

**Contents:** [Dark Engine asset search priority (`BuildModPaths`)](#dark-engine-asset-search-priority-buildmodpaths) · [Why normal `.kpf` mods cannot override FM assets on their own](#why-normal-kpf-mods-cannot-override-fm-assets-on-their-own) · [Methods for overriding FM assets](#methods-for-overriding-fm-assets) · [Localization & `$kexlang` fallback (FM translations)](#localization--kexlang-fallback-fm-translations) · [Engine limits & gotchas](#engine-limits--gotchas) · [Launching directly into a Fan Mission on startup (`-fm=name` vs `cam_mod.ini`)](#launching-directly-into-a-fan-mission-on-startup--fmname-vs-cam_modini) · [Steam vs. GOG & Heroic parity (`1.1.7352.0`)](#steam-vs-gog--heroic-parity-1173520) · [See also](#see-also)

---

## Dark Engine asset search priority (`BuildModPaths`)

In `Thief1Remastered.exe` (`0x1404a34fb`–`0x1404a36ba`), `BuildModPaths` constructs the Dark Engine asset search list in **highest → lowest** priority order:

| Priority | Source | Notes |
|---|---|---|
| **1** | `uber_mod_path` | Read from `cam_mod.ini`. Default in `base.kpf` (`defaults/cam_mod.ini`): `./res+kpf:/ubermod`. |
| **2** | `kpf:/mods/<mod_hd>` | Added only when an FM is active, its `campaigninfo.json` sets `"mod_hd": "<name>"`, **and** Remastered Graphics (`kpf:/mods/thiefee`) is enabled (e.g. `fms/thief-ttm.kpf` → `mods/ttm_hd.kpf`). |
| **3** | Active FM | `kpf:/fms/<fm_name>` (or `workshop:<id>`). |
| **4** | `mod_path` | All enabled mods configured in **Extras → Mods** (in list order). |
| **5** | `resname_base` | `./` + `kpf:/` (hardcoded startup archives: `base.kpf`, `thief.kpf`, `thiefee.kpf`, `t1vault.kpf`). |

Because **Extras → Mods** places mods into `mod_path` (priority **4**), any asset bundled inside the active FM (priority **3**) shadows normal `.kpf` mods—for example, `fms/thief_2.kpf` ships `snd/SFX/BJ_BODY1.wav`, which overrides normal `mods/*.kpf` archives that replace that file.

---

## Why normal `.kpf` mods cannot override FM assets on their own

Disassembly of `modmanager.cpp` and `RmlMods.cpp` confirms there is no built-in way for a normal mod archive alone to promote itself above FMs:

- **No `uber_mod_path` console commands**: The complete set of `mod_*` commands in `Thief1Remastered.exe` is `mod_add`, `mod_remove`, `mod_position`, `mod_sort_up`, `mod_sort_down`, `mod_apply`, `mod_list`, `mod_config_load`, `mod_config_save`, `mod_fm_list`, `mod_fm_set`, and `mod_fm_reset`. All of them operate exclusively on `mod_path`.
- **No undocumented `modinfo.json` override flag**: `RmlMods.cpp` (`0x14028cb92`–`0x14028d0e7`) only reads UI metadata (`title`, `author`, `version`, `description`, `requirements`) and `hidden`. There is no `uber`, `priority`, or `override_fm` property.
- **Fixed virtual mount prefix (`MountMod`, `0x1404a3df0`)**: Every `.kpf` in `mods/` is mounted under virtual prefix `mods/<name>/` (`kpf:/mods/<name>/`), never at `kpf:/` root—so a `.kpf` in `mods/` cannot inject files into `kpf:/ubermod/`.
- **Only `mod_path` archives get mounted (`MountAllMods`, `0x1404a4300`)**: Only calls `kexPakFileLocal::LoadZipFile` for **enabled** entries in `mod_path` (plus the active FM and its `mod_hd`). Disabled mods are stored with a `*` prefix (`*kpf:/mods/<name>`) and are not mounted at all. A `.kpf` referenced *only* in `uber_mod_path` is never mounted and logs `path not found`.

---

## Methods for overriding FM assets

### Method 1: Drop loose files into `./res/` (works out of the box)

The default `cam_mod.ini` (`base.kpf` → `defaults/cam_mod.ini`) already ships with:

```ini
uber_mod_path ./res+kpf:/ubermod
```

- Loose files placed under `<game_dir>/res/` using their normal relative path (e.g. `res/snd/SFX/BJ_BODY1.wav`, `res/materials/...`, `res/strings/...`) resolve as `base:/res/` at **priority 1**.
- Requires no `cam_mod.ini` edits, no `-local` launch flag, and survives clicking **Apply** in **Extras → Mods**.
- **Trade-off**: Because `./res/` is a single shared folder, individual mods cannot be toggled in the Mods UI, and multiple override mods touching the same relative path will overwrite each other on disk.

### Method 2A: Separate unpacked folders in `uber_mod_path` (cleanest isolation; safe for `.dml` & `.nut`)

Place each override mod in its own folder (e.g. `./ubermods/<mod>/...`) and prepend them left-to-right (highest priority first) in `Saved Games/Nightdive Studios/Thief Remastered/cam_mod.ini`:

```ini
uber_mod_path ./ubermods/my_mod_a+./ubermods/my_mod_b+./res+kpf:/ubermod
```

`mod_config_save` (`0x14049fd10`, filtered via `0x14049b8e0`) only writes `mod_path`, `fm`, and `fm_path` back to `cam_mod.ini`, so your custom `uber_mod_path` line is **preserved** when players use **Extras → Mods → Apply**.

### Method 2B: List `.kpf` mods once in `cam_mod.ini` and toggle them in the Mods menu

Ideal for **FM translations and static asset packs** (`strings/`, `books/`, `subtitles/`, `intrface/`, `snd/`, `movies/`, `materials/`, `mesh/`, `obj/`, `fam/`), where players want to toggle `.kpf` packs in **Extras → Mods** without editing `cam_mod.ini` repeatedly:

1. Ship each override pack as a standard `.kpf` in `mods/` with a `modinfo.json` (e.g. `mods/ptbr_blackparade.kpf`, `mods/ptbr_ttm.kpf`, `mods/ptbr_thief2.kpf`).
2. Perform a **one-time** edit in `Saved Games/Nightdive Studios/Thief Remastered/cam_mod.ini`:

   ```ini
   uber_mod_path kpf:/mods/ptbr_blackparade+kpf:/mods/ptbr_ttm+kpf:/mods/ptbr_thief2+./res+kpf:/ubermod
   ```

3. Switch packs purely from **Extras → Mods → Enable / Disable → Apply**:
   - **Disabled** (`*kpf:/mods/<name>` in `mod_path`) → `MountAllMods` skips mounting the `.kpf`, so its `uber_mod_path` slot is an inert `path not found`.
   - **Enabled** (`kpf:/mods/<name>` in `mod_path`) → `MountAllMods` mounts it at `kpf:/mods/<name>/`, so `uber_mod_path` resolves it **before** the active FM.

> [!WARNING]
> **Avoid Method 2B for mods with `.dml` patches or `.nut` Squirrel scripts.**
> `darkdbmod` and the Squirrel loader (`0x1402dc81c`) scan both `uber_mod_path` and `mod_path`, so a `.kpf` present in both lists can have its `.dml` patches or `.nut` scripts queued/executed twice. Use Method 1 (`./res/`) or Method 2A (unpacked folder in `uber_mod_path`) for `.dml`/`.nut` FM overrides.

### Method 3: `"mod_hd"` in an FM's `campaigninfo.json`

When repackaging or authoring an FM, setting `"mod_hd": "<mod_stem>"` in the FM's `campaigninfo.json` causes the engine to automatically mount `mods/<mod_stem>.kpf` at **priority 2** (above that FM), just as `fms/thief-ttm.kpf` mounts `mods/ttm_hd.kpf`.

- **Limitations**: Only applies to that specific FM, requires modifying the FM's `campaigninfo.json`, and is only loaded while Remastered Graphics (`kpf:/mods/thiefee`) is enabled.

### Method 4: `-local` launch flag (`local/ubermod/` & KEX UI `local/menu/`)

At startup (`0x14015e3b0`), the engine loads `base.kpf`, `thief.kpf`, `thiefee.kpf`, and `t1vault.kpf`, checks `"-local"` (`0x140c5da04`, gated by a single `je` at `0x14015e45e`), and if present calls `kexPakFileLocal::AddPhysicalDirectory(<game_dir>/local)` onto `kpf:/` root:

- `<game_dir>/local/ubermod/` maps to `kpf:/ubermod/`, which is already included in the default `uber_mod_path` (`./res+kpf:/ubermod`).
- `<game_dir>/local/menu/` overrides RmlUI and Lua UI files (`menu/*.rml`, `menu/lua/*.lua`, `menu/rcss/*.rcss`), which load through the KEX VFS directly.

### Method 5: KEX core archive injection via `D3DCOMPILER_47.dll` proxy (`langhook`)

KEX-layer assets (`localization/loc_*.txt`, KEX fonts, Vault `vault/*.json`, splash graphics) are read only from core startup archives (`base.kpf`, `thief.kpf`, `thiefee.kpf`, `t1vault.kpf`), outside `mod_path` and `fms/`:

- **Verified MIT implementation (`raven4444/thief-tdp-remastered-pl`)**: Scans `.rdata`/`.text` dynamically for `"t1vault.kpf"` (`lea rdx` + `lea rcx, g_pakObj` + `call [rax+slot]`), hooks `CreateFileW`/`CreateFileA` in the exe IAT until `g_pakObj`'s vtable is initialized, swaps that `AddArchive` vtable slot, and mounts `<game>\lang\*.kpf` and `<game>\lang\<g_language>\*.kpf` right after `t1vault.kpf` (up to `32` archives total).
- **Trade-offs**: Avoids hardcoded offsets and exe patching, requires `WINEDLLOVERRIDES="d3dcompiler_47=n,b" %command%` on Linux/Proton, and two independent `D3DCOMPILER_47.dll` proxies conflict unless chained.

---

## Localization & `$kexlang` fallback (FM translations)

- **KEX UI localization**: Uses `base.kpf` `localization/loc_<lang>.txt` (including `loc_portuguese.txt`), mapping `"portuguese"` → `"pt"` and `"brazilian"` → `"pt-BR"` (`0x14026b76f`–`0x14026b7a8`).
- **Dark Engine `$kexlang` expansion (`0x140590b80`–`0x140590f4c`)**: Only maps `fr` → `french` and `de` → `german`. Every other language—including Portuguese / Brazilian Portuguese—falls back to `english`.
- **Language-subdirectory precedence & `snd/` indexing**: KEX resolves `<dir>/<lang>/<file>` ahead of language-neutral `<dir>/<file>`, and Dark Engine indexes `snd/` audio globally by sample filename across subdirectories. When merging Thief II `.crf` archives into an FM `.kpf`, base `.../english/...` entries and same-basename `snd/` files (including `thief.kpf` / `thiefee.kpf` paths) shadow classic FM overrides unless unshadowed (see [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks#kex-fm-packaging-media--unshadowing-rules)).
- Because of `$kexlang` fallback, FM translations for other languages collide with the FM's own `strings/english/`, `books/english/`, and `subtitles/` assets and must be placed in `uber_mod_path` to override the FM.

---

## Engine limits & gotchas

| Limit | Cap / Address | Effect |
|---|---|---|
| **`mod_path` string length (`BuildModsList`)** | `255` chars (`256`-byte stack buffer at `0x14049fa8f` in `1.1.7314`) | Truncated enabled/disabled entries past byte `255` when **Extras → Mods** refreshed or saved; **fixed in Hotfix #1 (`1.1.2`)**. |
| **Combined `uber_mod_path` + `mod_path`** | `63` total entries (`0x1404a3600`) | Exceeding `63` paths aborts FM activation (`"Too many paths in 'uber_mod_path', can't activate FM!"`). Every entry in `uber_mod_path` counts even if unmounted. |
| **Runtime path splitter** | `128` (`0x80`) split entries (`0x1402dc2e0`) | Shared cap across `uber_mod_path`, `mod_path`, and `load_path` (dynamically sized per string). |
| **`fm.cfg` exclusions** | `0x1404a53d0` | NewDark exclusions can strip matching paths (or `*`) from both `mod_path` and `uber_mod_path`. |
| **`fm.cfg` `starting_mission` & `mission_map` leakage** | `0x140423720`, `0x1404237d0`, `0x1402b80cf` (`1.1.7314`) | `thief.start_game` overrides Mission Select when `starting_mission` or `starting_mission_id` is set, and `thief.load_campaign()` never unsets prior `fm.cfg` variables across campaign switches. |

### 255-character `mod_path` truncation limit (`BuildModsList`, fixed in Hotfix #1 / `1.1.2`)

*(Verified in launch build `Thief1Remastered.exe` `1.1.7314`, SHA-256 `6b15368b15c6a1309c4f10e050bd558e218072e7021e26f43415090ae036f31c`; fixed in Hotfix #1 `1.1.2`.)*

- **Root cause**: Although the runtime path loader (`0x1402dc2e0`) and `BuildModPaths` (`0x1404a367d`, `0x1404a5405`) use dynamically sized buffers, `BuildModsList` (`0x14049fa8f`, `0x14049faea`, `0x14049fb0c`) copies `mod_path` into a fixed **`256`-byte (`0x100`)** stack buffer and writes a NUL terminator at offset `255` (`0xff`).
- **Budget impact**: Each `mod_path` entry takes `kpf:/mods/<name>+` (~20–36 characters; disabled entries stay as `*kpf:/mods/<name>+` and still count), so ~9–10 mods can exceed `255` characters.
- **Truncation cascade**: Opening **Extras → Mods**, clicking **Apply**, or calling `shock2.mods_enable` cuts off anything past character `255`, logging `WARN [mods] (BuildModsList) - Failed to load modinfo.json for: kpf:/mods/...` or `kpf:/m`. Mods past the cutoff disappear, and `mod_config_save` (`0x14049fdb6`) writes the truncated fragment back to `cam_mod.ini` and `cam_user.cfg`.
- **Interaction with `uber_mod_path`**: Because `MountAllMods` (`0x1404a4300`) only mounts `.kpf` archives enabled in `mod_path`, Method 2B still consumes characters inside `mod_path`'s `255`-character budget.
- **Workarounds**:
  1. **Shorten `.kpf` filenames** in `mods/` to fit more entries under `255` characters (mods shipping `mcm.rml` continue to register dynamically in MCM under shorter `.kpf` names, and MCM v1.5.0+ ships as `ae-mcm.kpf` while skipping probes on both `ae-mcm` and `thief-mcm`).
  2. **Remove** unused mods from the active list in **Extras → Mods** instead of leaving them disabled (`*kpf:/mods/<name>`).
  3. **Use unpacked loose directories in `uber_mod_path`** (Method 1 `./res/` or Method 2A `./ubermods/<mod>/`) for always-on non-MCM mods, which takes zero characters in `mod_path`.
  4. **Delete corrupted trailing fragments** (such as `kpf:/m` or partial mod names) from `mod_path` in `cam_mod.ini` and `cam_user.cfg` if truncation already happened.
- **Patch status**: **Fixed in Hotfix #1 (`1.1.2` / `1.1.7352.0`, Steam `buildid 27330325`)** — Disassembly confirms `BuildModsList` (`0x1404a0ec8`–`0x1404a0eec`) now passes a dynamically growable buffer (`256`-byte initial SBO capacity grown via `0x140053860` inside `config_get_raw` at `0x14094a010`) instead of a fixed `char[256]` stack buffer, and `mod_config_save` (`0x1404a11b0`–`0x1404a11dd`) writes via a dynamic `kexStr`. The separate `63`-entry combined `uber_mod_path` + `mod_path` cap remains unchanged, and the workarounds above still apply to unpatched `1.1.7314` installs.

### Other load-order limits

- **Priority when multiple `uber_mod_path` KPFs are enabled**: Left-to-right order in `uber_mod_path` takes precedence over the sort order shown in **Extras → Mods**.
- **Config file to edit**: Put `uber_mod_path` in `cam_mod.ini` (`0x1404a467c`); `cam_user.cfg` is separate.
- **Extension precedence**: Ensure the FM does not ship a higher-priority extension for the same asset (e.g. `.ogg` vs `.wav`, or a `.mtl` material override). In `1.1.7352.0`, `cImageResourceType::EnumExtensions` (`0x1409a9d10`, table at `0x140f8ee50`) searches high-res image extensions in order: `.dds`, `.png`, `.tga`, `.bmp`, `.pcx`, `.gif`, `.cel`.
- **Remastered `thiefee.kpf` `.mtl` `render_material_only 1` shadowing**: `mods/thiefee.kpf` redirects vanilla terrain textures via `fam/<family>/<name>.mtl` files that include `../_ND/<family>/<name>.inc` (`render_material_only 1` pointing to `fam/_ND/...`). When Remastered Graphics (`kpf:/mods/thiefee`) is enabled, a higher-priority texture mod that overrides a `fam/` image without also providing a matching `.mtl` is still shadowed by `thiefee.kpf`'s `.mtl`.
- **KPF archive path casing and slashes**: `kexPakFileLocal::LoadZipFile` (`0x14007e34b` in `1.1.7352.0`) lowercases entry keys via `0x140098ef0` without rewriting `\` to `/`; use lowercase forward slashes (`/`) for `.kpf` entry paths and `.mtl` `texture` directives (failed texture binds render solid magenta).
- **Plain subfolders inside `mods/`**: As noted by **Harbringer2207** ([taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods)), the Mods menu lists every loose directory in `mods/` as a mod entry; keep companion guides or helper folders outside `mods/`.
- **`menu/` files inside mod `.kpf` archives**: Ignored by the RmlUi menu loader because menus read from the KEX VFS (`base.kpf` + `-local`), outside `mod_path`.
- **Deflated `.mis` entries**: While general mod assets use `ZIP_STORED`, KEX reads `ZIP_DEFLATED` `.mis` entries inside `.kpf` archives (~`6:1` compression, tested in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods)).

### Mods-menu `modimage.png` thumbnail bug (`LoadTexture` / `LoadBinaryFromZip`)

*(Initially identified by **Harbringer2207** in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop); disassembly and strings locally verified in `Thief1Remastered.exe` `1.1.7314` and `base.kpf`.)*

Local `.kpf` mods in `mods/` never show their `modimage.png` thumbnail in **Extras → Mods**, whereas Steam Workshop mods do:

1. `base.kpf :: menu/mods.rml` (line 50) binds `<img class="mod_image" data-attr-src="selected_mod.image_url"/>`. Local `.kpf` entries supply `mod://kpf:/mods/<slug>`, while Workshop entries supply `mod://workshop:<id>`.
2. `kexShock2RmlContainer::LoadTexture` (`0x1405b0b20`) parses the outer URI via `0x14009dcd0` into five `kexStr` fields (`+0x00` scheme, `+0x28` authority, `+0x50` path, `+0x78` query, `+0xa0` fragment).
3. For `mod://kpf:/mods/<slug>`, the `/` stops the outer authority at `"kpf:"` and puts `"/mods/<slug>"` into `path`. At `0x1405b0d9e`–`0x1405b0dbf`, `LoadTexture` re-parses **only** the authority field (`[rbp+0x538]`), dropping `path`, and passes `"modimage.png"` (`0x140ceef60`) to `LoadBinaryFromZip` (`0x14049cfa0`).
4. Workshop URIs (`mod://workshop:<id>`) contain no `/`, so `"workshop:<id>"` remains intact in authority and enters the `"workshop"` (`0x140ccf2f8`) branch. Local mods arrive with an empty path `""`, so `LoadBinaryFromZip` formats `"{}{}{}"` (`0x140ccf55c`) with `(basepath, "", ".kpf")` / `".zip"` (`0x140ccfb40`), attempts to open `<game_dir>.kpf`, and fails in `LoadBinaryFromZip_Internal` (`0x14049cc40`).
5. **Status in Hotfix #1 (`1.1.2` / `1.1.7352.0`)**: Disassembly confirms the bug remains unfixed — `LoadTexture` (`0x1405b221e`–`0x1405b2261` -> `LoadBinaryFromZip` `0x14049e3d0` with `"modimage.png"` at `0x140cf12f0`) still re-parses only authority `[rbp+0x538]` and drops `"/mods/<slug>"`.

### `fm.cfg` `starting_mission` override and `thief.load_campaign()` leakage

*(Verified in launch build `Thief1Remastered.exe` `1.1.7314`.)*

Defining `starting_mission` or `starting_mission_id` in an FM's `fm.cfg` overrides Mission Select inside that FM and leaks into subsequent campaigns switched via `thief.load_campaign()`:

1. `thief.start_game(mission, diff, loot)` (`0x1402adae0` → `0x140423650`) initializes the target mission (`[rsp+0x58]`) from the requested `mission` argument (`esi > 0 ? esi : g_NextMission [0x1419d0a50]`).
2. At `0x140423720`, it queries `config_get_raw("starting_mission", ...)` (`0x140cb83e8`). When defined and `> 0`, it overwrites `[rsp+0x58]` with `starting_mission`, reads `mission_map` (`0x140cb83c8` at `0x140423777`, falling back to the Thief 2 (`0x140f57010`) or 13-mission 1998 TDP (`0x140f57090`) table), and indexes `mission_map[starting_mission - 1]` (1-based). If `starting_mission - 1 >= map_len` or the mapped entry is `0`, `0x1404237af` falls back to `g_NextMission` (`0x1419d0a50`), which defaults to `1` (`miss1.mis`, Keeper Training).
3. At `0x1404237d0`, it also unconditionally queries `config_get_raw("starting_mission_id", ...)` (`0x140c7c418`) and writes the final mission ID to `g_NextMission`.
4. `fm.cfg` values are loaded into the global Dark Engine config table (`0x141898dc0`, via `0x1404a5e82`). Switching campaigns at runtime via `thief.load_campaign()` (including returning to base *The Dark Project* or switching to another FM that omits those keys) leaves `starting_mission`, `starting_mission_id`, `mission_map`, and other `fm.cfg` variables (such as `jump_speed_boost`) intact in memory. `base.kpf::defaults/user.cfg` defines Thief Gold's `mission_map 1 2 3 4 5 15 6 7 16 9 17 10 11 12 13 14 18`, whereas unsetting `mission_map` makes `Thief1Remastered.exe` (`0x1402b8d14` in Mission Select / `0x140424a10` in `thief.start_game` in `1.1.7352.0`) fall back to the hardcoded 13-mission 1998 TDP table at `0x140f57090`, assigning Gold missions `15`, `16`, and `17` sort key `0x7fffffff` (`INT_MAX`) and pushing them out of order past Mission 12.

- **Omit `starting_mission` and `starting_mission_id` from FM `fm.cfg` files**: Setting `starting_mission 1` forces mission 1 regardless of Mission Select; setting `starting_mission 24` alongside a 1-element `mission_map 24` indexes out of bounds and falls back to `miss1.mis` (Keeper Training) both inside that FM and after switching back to the base campaign.
- **How Remastered discovers starting missions**: Nightdive's shipped campaigns (`tdp_1998.kpf`, `thief-ttm.kpf`) and Workshop FMs (including single-mission non-`miss1` FMs such as `ABHSW` at `miss20.mis`) omit `starting_mission` from `fm.cfg`. Mission Select discovers active missions from `strings/missflag.str` (`miss_N: "skip"` scanned at `0x14043b230`), with optional `mission_map` in `fm.cfg` for non-sequential multi-mission campaigns.
- **Defensive Lua hook for campaign switchers**: RmlUi Lua campaign switchers (such as `thief-mcm`) can guard against third-party FMs by calling `kex.execute("unset starting_mission")`, `kex.execute("unset starting_mission_id")`, and `kex.execute("set mission_map 1 2 3 4 5 15 6 7 16 9 17 10 11 12 13 14 18")` immediately **before** `thief.load_campaign()`. Dark Engine's `set` command (`0x1403361a0`–`0x140336225` in `1.1.7352.0`) stores the entire remainder after whitespace as the multi-token value, restoring `defaults/user.cfg`'s base map while still letting any newly mounted FM's `fm.cfg` overwrite `mission_map`. Verified in-game to keep all three Thief Gold missions (`15`, `16`, `17`) visible in campaign order and launchable from Mission Select.

---

## Launching directly into a Fan Mission on startup (`-fm=name` vs `cam_mod.ini`)

`-fm=name` is still parsed by `Thief1Remastered.exe`, but it fails for `.kpf` Fan Missions because `ModManagerInit` (`0x1404a45d0`) mounts archives before reading command-line FM flags:

1. `0x1404a467c` loads `cam_mod.ini`.
2. `0x1404a473d`–`0x1404a4757` reads `fm` from `cam_mod.ini` into `g_ActiveFM` (`0x14049c750`).
3. `0x1404a475c` calls `MountAllMods()` (`0x1404a4300`), which mounts `fms/<g_ActiveFM>.kpf` (or `workshop:<id>`) into KEX VFS (`kpf:/fms/<name>/`) and mounts its `mod_hd` archive if configured.
4. `0x1404a476b` calls `mod_config_save()` (`0x14049fd10`), which clears `fm` and `fm_path` whenever `g_ActiveFM` is empty (leaving `fm_path` at the default physical folder `fms`).
5. `0x1404a4779` calls `InitModPaths` (`0x1404a3340`) last, which finally parses `-fm=name` (`0x1404a3450`–`0x1404a34f6`) and calls `SetCurrentFM(name)` (`0x1404a2f50`).

Because `-fm=name` runs after `MountAllMods()`, the `.kpf` archive is never mounted, so `-fm=thief_2` looks for a loose directory `./fms/thief_2/` instead of `fms/thief_2.kpf`. KEX's `-setvar` (`0x140142a50`) only sets KEX cvars and does not set Dark Engine's `fm` config variable either.

### Working startup options

- **Set `fm` in `cam_mod.ini` before launching (works for `.kpf` and Workshop FMs)**:
  Add the `.kpf` stem (or `workshop:<id>`) to `Saved Games/Nightdive Studios/Thief Remastered/cam_mod.ini`:

  ```ini
  fm thief_2
  fm_path kpf:/fms
  ```

  Because `ModManagerInit` reads `fm` before calling `MountAllMods()`, it mounts the `.kpf`, loads any `"mod_hd"` pack from `campaigninfo.json`, and boots straight into that FM. Per-FM shortcuts can use a small wrapper script to write or clear the `fm` line right before launching `Thief1Remastered.exe`.
- **Extract the FM into a physical folder (`<game_dir>/fms/<folder_name>/`)**:
  Unpacked loose-folder FMs do load via `-fm=<folder_name>`, because `SetCurrentFM` resolves against `./fms/`. However, `g_ActiveFM` remains empty on this path, so KEX features tied to `g_ActiveFM` (such as auto-mounting `"mod_hd"` from `campaigninfo.json`) are skipped.

---

## Steam vs. GOG & Heroic parity (`1.1.7352.0`)

Direct comparison of unmodified Steam and GOG `1.1.7352.0` installs confirms identical mod-loading mechanics alongside a few binary and launcher differences:

| Build | Size (bytes) | SHA-256 | Store / Networking DLL | Notes |
|---|---:|---|---|---|
| **Steam `1.1.7352.0`** (`buildid 27330325`) | `22,874,112` | `794f41e73f0d978f94ad6b999a14a49d8ffa7af04c073c0ed617ae36a0176c1f` | `steam_api64.dll` | Includes Steam Workshop support. |
| **GOG `1.1.7352.0`** (Game ID `1477689565`) | `22,303,744` | `110949757c199592f6d55d486ce6c93a8481723fd99783abdd1a50881ac41680` | `Galaxy64.dll` | Steam Workshop compiled out; all function and global RVAs shift relative to Steam. |

- **Archives & core scripts**: Shipped `.kpf` archives (`base.kpf` differs only in ZIP timestamps), `menu/` RML/Lua files, and script DLL code are identical between Steam and GOG.
- **Mod loader parity**: `-local`, `GetUserDirectory` (`Saved Games\Nightdive Studios\Thief Remastered`), `ScriptModuleInit`, `squirrel.ini`, and cross-filesystem symlinks under `local/menu/` and `mods/` behave the same way on GOG as on Steam.
- **Default launch flags**: GOG launches without `-local` by default. Mods shipping `local/` overrides (such as MCM) require adding `-local` in GOG Galaxy, a standalone GOG shortcut, or Heroic Game Settings.
- **Windows & Wine paths**: Installers checking Windows registry entries should query `SOFTWARE\WOW6432Node\GOG.com\Games\1477689565` and `SOFTWARE\GOG.com\Games\1477689565`. On Linux, non-Steam Wine/GOG prefixes can store user files under `drive_c/users/<user>/Saved Games/Nightdive Studios/Thief Remastered/` instead of `steamuser/`.
- **Heroic launcher cache caveat**: Heroic keeps `GamesConfig/1477689565.json` cached in memory while open. If an external tool or mod manager adds `-local` to that JSON file while Heroic is running, Heroic continues launching `gogdl` without `-local` until Heroic is restarted or the game's settings are re-saved inside Heroic.

---

## See also

- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [Dormant multiplayer stack, New Sky, and engine bugs](Research-Dormant-Multiplayer-and-Engine-Bugs)
- [Mods, KEX packaging, and config paths](Mods)
- [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks)
