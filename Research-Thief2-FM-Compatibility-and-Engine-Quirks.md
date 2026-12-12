> [Home](Home) · [Configuration and Modding](Research#configuration-and-modding) · Thief II FM Quirks

# Thief II FM compatibility & KEX engine quirks

Reverse-engineering notes, binary addresses, DML/property pitfalls, Squirrel runtime details, and native `.dll` vs. 32-bit `.osm` differences discovered while porting *Thief II: The Metal Age* into *Thief: The Dark Project Remastered* (`Thief1Remastered.exe`) as a `.kpf` FM package.

| At a Glance | Details |
|---|---|
| **Category** | [Configuration and Modding](Research#configuration-and-modding) |
| **Verified Against** | `Thief1Remastered.exe`, `gen-windows-x86_64.dll`, `thiefee.kpf`, `thief.kpf`, `thief_2/gen.osm` |
| **Key Targets** | `0x1409cc629` (`.dds`), `0x140966de0` (`SetObjScripts`), `++Receptron`, `StdTrap`, `convict`, `NDPlayer` |

**Contents:** [Engine crashes & DML hazards](#engine-crashes--dml-hazards) · [Native 64-bit DLLs vs. 32-bit `gen.osm` & Squirrel runtime](#native-64-bit-dlls-vs-32-bit-genosm--squirrel-runtime) · [KEX FM packaging, media & unshadowing rules](#kex-fm-packaging-media--unshadowing-rules) · [See also](#see-also)

---

## Engine crashes & DML hazards

| Hazard | Address / Cause | Fix |
|---|---|---|
| **Uncompressed 32-bit BGRA `.dds`** | Crash / R/B swap at `+0x9cc629` (`1.1.7314`) / `0x1409cda99` (`1.1.7352.0`: `add rbx, 0x50` before `swapRB` `0x1409cc4e0`) | Convert `.dds` textures to lossless 8-bit RGBA `.png` or compressed BC7/DXT5 `.dds`. |
| **DXT1 1-bit alpha `.dds`** | `0x1409cc810` sets opaque `flags=0x500`; Vulkan `0x1400dde4b` maps to `VK_FORMAT_BC1_RGB_UNORM_BLOCK` | Re-encode alpha-cutout DXT1 textures as DXT3/DXT5/BC7 `.dds` or 8-bit RGBA `.png`. |
| **Recursive `SetObjScripts`** | Crash (`0xc0000005`) at `+0x966de0` from `Object.AddMetaProperty` inside `OnBeginScript()` | Defer initial `Object.AddMetaProperty` calls to `OnSim()` (`message().starting` + flag). |
| **Non-idempotent `.dml` Act/React** | Bare or `+Receptron` / `+StimSource` leaks `ILinkQuery` across mission reloads | Use `++Receptron` and `++StimSource` in `.dml` overlays. |
| **`cRadiusPropagator` raycast default** | `+0x39ffe0` sets `Flags = 1` (LOS raycast) + Thief II `WaterArrFX` lacks `WaterStim` | Add `++StimSource "WaterArrFX" "WaterStim"` with `"Flags" "[None]"` in `Life` and `Shape`. |

### Uncompressed 32-bit BGRA `.dds` crash (`0x1409cc629` / `0x1409cda99`)
- **Symptom**: Color channel swap or instant crash in `Thief1Remastered.exe` when loading `.dds` textures (often shipped in legacy high-res packs or Thief II mods) that use uncompressed 32-bit RGB/BGRA pixel formats (`PF_RGB` `0x40`/`0x41` without FourCC `0x04`, `bpp == 32`).
- **Root cause (`1.1.7352.0`)**: Inside `ResDdsReadImage`, at `0x1409cda99`–`0x1409cdae7`, the mip loop increments `rbx` by `0x50` before calling `swapRB` (`0x1409cc4e0`), leaving mip 0 with R/B unswapped and reading the next uninitialized `grs_bitmap` slot. The 24-bit BGR path at `0x1409cd3cc`–`0x1409cd3ed` swaps before advancing and avoids this crash.
- **Fix**: Convert uncompressed 32-bit `.dds` assets to lossless 8-bit RGBA `.png` (or compressed BC7/DXT5 `.dds`) during FM packaging.

### DXT1 1-bit alpha dropped as opaque (`0x1409cc810` / `0x1400dde4b`)
- **Root cause**: `ResDdsReadImage` (`0x1409cc810`–`0x1409cc849`) assigns opaque `flags = 0x500` (omitting `BMF_TRANS`) to `DXT1` bitmaps, and the Vulkan format lookup (`0x1400dde4b`) maps `DXT1` (`14`) to `VK_FORMAT_BC1_RGB_UNORM_BLOCK` (`0x83`) rather than `BC1_RGBA_UNORM_BLOCK`, making 1-bit punch-through cutouts render solid.
- **Fix**: Re-encode alpha-cutout DXT1 textures as DXT3/DXT5/BC7 `.dds` or 8-bit RGBA `.png`.

### Recursive `cScriptMan::SetObjScripts` crash (`0x140966de0`)
- **Symptom**: Access Violation (`0xc0000005`) at `Thief1Remastered.exe+0x966de0` (`cScriptMan::SetObjScripts`), with dozens of nested recursive `0x140966d03` -> `SendBeginScripts` -> `0x14039037e` (`Object.AddMetaProperty`) frames.
- **Root Cause**: Calling `Object.AddMetaProperty(...)` synchronously inside `OnBeginScript()` mutates script attachments while `SendBeginScripts` is still iterating or initializing scripts on objects.
- **Fix**: Defer any initial `Object.AddMetaProperty(...)` setup to `OnSim()` (guarded by `message().starting` and a per-object `SetData` flag) instead of `OnBeginScript()`.

### `+Receptron` / `+StimSource` `ILinkQuery` leaks across mission restarts
- **Root Cause**: Bare `Receptron` / `StimSource` or `+Receptron` / `+StimSource` in `.dml` files can fail to replace cleanly or accumulate duplicate DarkDB link/receptron entries across mission reloads (`ILinkQuery` leak warnings and duplicated effects).
- **Fix**: Always use idempotent `++Receptron` and `++StimSource` in `.dml` overlays when adding Act/React entries.

### `cRadiusPropagator::Describe` raycast default (`0x14039ffe0`) & `ND-WaterSplash`
- **Root Cause**:
  1. `cRadiusPropagator::Describe` (`Thief1Remastered.exe+0x39ffe0`) initializes `sRadiusSourceShape` (`0x140c94140`) with `Flags = 1` (`"Line of Sight (raycast)"` enabled by default). Any `++StimSource` with `Propagator "Radius"` that omits explicit `Shape { "Flags" "[None]" }` performs strict raycast occlusion checks (`0x1403a015e`), failing on stacked torches or recessed flames (e.g., Mission 1 west storeroom and upstairs fireplace).
  2. `mods/thiefee.kpf/sq_scripts/content/tweaks/tweaks_arrows.nut` redirects `H2OCore` and `HolyH2OCore` `CfgTweqEmit["Emit what"]` from `"H2OSplash"` to `"ND-WaterSplash"`. In Thief 1 (`thief.kpf`), `H2OCore`/`HolyH2OCore` inherit `WaterStim` from `H2OSplash`, whereas in Thief II (`dark.gam`), they inherit from sibling `WaterArrFX` (`-2030`) which has no `WaterStim` source.
- **Fix**: Attach `++StimSource "WaterArrFX" "WaterStim"` (`Intensity 6.0`, `Propagator "Radius"`, `Period 5000`, `Max Firings 1`, `Radius 3.5`, `Dispersion "Linear"`) with `"Flags" "[None]"` in both `Life` and `Shape`.

---

## Native 64-bit DLLs vs. 32-bit `gen.osm` & Squirrel runtime

### `sq_scripts/init.nut` shadowing
- Putting `sq_scripts/init.nut` inside an FM `.kpf` completely shadows `mods/thiefee.kpf/sq_scripts/init.nut`, breaking `NDPlayer`, `PlayerCore`, archetypes, UI overlays, and Remastered fixes. Keep `sq_scripts/init.nut` absent from FMs and place all FM scripts in custom-named `.nut` files (`sq_scripts/<name>.nut`), which the engine auto-loads.

### Missing Thief II `StdTrap` / `TrapFlags` in `gen-windows-x86_64.dll`
- Thief 1 Remastered's `gen-windows-x86_64.dll` is built on Thief 1's `gen.osm`, which lacks Thief II's unified `StdTrap` / `TrapFlags` bitmask handling (`Once = 0x01`, `Invert = 0x02`, `NoOn = 0x04`, `NoOff = 0x08`) on trap classes (`TrapRelay`, `TrapConverse`, `TrapPatrol`, `TrapRelease`, `TrapTeleporter`, `TrapSetQVar`, `TrapRequireAll`, `TrigFlicker`).
- For example, `RelayTrap` `316` in *Running Interference* has `TrapFlags = 7` (`Once | Invert | NoOn`) to invert `"TurnOff"` from the north basement torch into `"TurnOn"` for the starting guard conversation (`534`) and tutorial cue (`113`), and Soulforge `1679` requires `Once`. Native `TrapRelay` (`0x18000e680`) ignores `TrapFlags` and forwards raw `"TurnOff"`.
- **Workaround**: Override archetype traps carrying default `TrapFlags` (`Inverter`, `CreateTrap`) and any concrete mission object with `TrapFlags != 0` via fingerprinted DML (`"Don't Inherit" TRUE`) to `TrapFlags`-aware Squirrel subclasses, preserving any extra non-trap script slots (e.g., `VOSounds`).

### `Don't Inherit = TRUE` blocking native 64-bit base scripts
In Thief II's `dark.gam`, C++ scripts often subclassed another script in 32-bit `gen.osm` and therefore set `"Don't Inherit" = TRUE` on the Thief II archetype. When that subclass is re-implemented in Squirrel (extending `SqRootScript`), `"Don't Inherit" = TRUE` blocks the native parent script in `gen-windows-x86_64.dll`:

| Archetype | Blocked Native Script & Impact | Fix |
|---|---|---|
| `gaslights` (`-3364`) | Blocks `Extinguishable` (leaves `SelfIllum`, model-5 `CfgTweqModels`, `AmbientHacked`, and `~ParticleAttachement` lit). | Set `"Don't Inherit" FALSE` on `gaslights` so native `Extinguishable` handles extinguishing. |
| `NumberButton` (`-2249`) | Blocks `StdButton` (`-447`) click sound (`"Event StateChange"`), `Locked` check, joint animation, and `"TurnOn"`. | Set `"Don't Inherit" FALSE`; keep Squirrel `NumberButton` focused on `TrapQVar` updates. |
| `HealingPotion` (`-2547`) | Blocks inherited `EatFood` potion consumption and healing on `TimedPotion`. | Set `"Don't Inherit" FALSE` and attach native `"EatFood"` + `"CloneContactFrob"` alongside `"TimedPotion"`. |

### `Garrett` (`-2099`) slot-3 `PlayerCheatScript` & `NDPlayer`
- Thief II `dark.gam` fills all 4 `Scripts` slots on `Garrett` (`["Sanctifier", "CamReturn", "SecretSounds", "PlayerCheatScript"]`). Nightdive's `mods/thiefee.kpf` attempts to append `NDPlayer` via slot assignment and logs `Couldn't find an empty slot for script 'NDPlayer'` if slot 3 is occupied by nonexistent dev script `PlayerCheatScript`. Clearing slot 3 on `Garrett` allows `NDPlayer` to attach cleanly.

### Third-party FM scripts, `TrapMetaProp` & `WelcomeRoom`
- **Legacy 32-bit FM binaries**: Bundles such as `*.osm`, `darkhooks.dlx`, `*.osl`, and authoring `user.cfg` cannot load on 64-bit KEX and should be stripped during FM packaging.
- **`tnhScript 3` (`whoopdedo/tnhscript`, GPLv3)**: Ships `sq_scripts/tnhScript.nut` and `extra/SqDoor.nut`, which run directly in Remastered Squirrel for common `tnhScript` classes (`TrapCamAttach`, `TrapFreezePlayer`, `GenericTrap`, etc.) with no native DLL needed. Keep GPLv3 packs external or downloaded on demand when building MIT-licensed tools.
- **`TrapMetaProp` `ScriptParams` casing**: Classic Thief II FMs frequently store uppercase or mixed-case `ScriptParams` link data (for example, `S1` to `-1629 FrobInert` and `R@1` to target buttons or doors). Squirrel re-implementations must trim whitespace and compare `s`/`a`/`r` prefixes and `@<tag>` keys case-insensitively.
- **`WelcomeRoom` (`gen.osm`)**: Posts `"Welcome"` and `"Farewell"` to the entering or exiting player on `OnPlayerRoomEnter` and `OnPlayerRoomExit`, while `goal_type_3` goto objectives are evaluated natively by `convict-windows-x86_64.dll` (`VictoryChecker`).

### Native AI behavior & `convict` parity
- `Thief1Remastered.exe` natively registers both `cAIDarkCameraBehaviorSet` (`"DarkCamera"` at `0x1404191d5`) and `cAIDarkTurretBehaviorSet` (`"Turret"` at `0x140419247`).
- `convict-windows-x86_64.dll` already handles Thief II goal quest variables (`GOAL_REVERSE_`, `GOAL_FINAL_`, `GOAL_BONUS_`, `GOAL_IRREVERSIBLE_`, `GOAL_OPTIONAL_`, `GOAL_SATISFIED_`).
- `miss11-windows-x86_64.dll` provides `HealingWaterFont` cleanly via `#script "miss11"` in `miss9.mis` and `miss16.mis`. Avoid loading `miss03` (`ExtractionZone` conflict) or `miss05` (`RamirezAlarm`).

### Squirrel API & C++ `userdata` quirks in `Thief1Remastered.exe`
- **42 bound Squirrel services** are registered around `0xf31000`–`0xf31400` in `.rdata`, including `DrkInv` (`CapabilityControl`, `AddSpeedControl`, `RemoveSpeedControl`), `DrkPowerups` (`TriggerWorldFlash`, `ObjTryDeploy`, `CleanseBlood`), `eEnvSoundLoc` (`kEnvSoundOnObj = 0`, `kEnvSoundAtObjLoc = 1`, `kEnvSoundAmbient = 2`), `Locked.IsLocked`, `Container`, `PGroup`, and `Listener`.
- **Sequential top-level `class ... extends ...` evaluation**: Squirrel evaluates top-level `class` declarations in file order at load time. Extending a base class declared later in the same `.nut` file throws `AN ERROR HAS OCCURED [the index '<Base>' does not exist]` in `darkscript.log` and aborts loading the remainder of that file, leaving every subsequent script class unregistered. Declare shared base classes (such as `T2StdTrap`) above all subclasses.
- **`cScrMsg` `userdata` `_get` vs. `in` operator**: `sFrobMsg` (`Frobber`, `Abort`, `SrcObjId`, `DstObjId`) and other C++ script message objects are bound as Squirrel `userdata` resolving fields through `_get`, not Squirrel tables. Expressions like `"Frobber" in message()` fail table-slot checks; use `try { local f = message().Frobber; } catch (e) {}` instead.
- **`Sound.PlayEnvSchema` vs. `PlaySchemaAtObject` & inventory `Enter` debounce**: `OnFrobInvEnd()` can fire twice in a single simulation tick when activated with `Enter` (debounce with `GetTime()` and check `message().Abort`). When `SignalWhistle` is frobbed from inventory, `Sound.PlaySchemaAtObject(self, "use_birdcall", player)` triggers `"use_birdcall"` reliably even where `PlayEnvSchema(..., "Event Activate", ...)` does not, and range checks (`WhistleCall`) must measure from the live `frobber` / `Player` position rather than the contained inventory item `self`.
- **`eContainEvent` constants**: `kContainQueryAdd = 0`, `kContainQueryCombine = 1`, `kContainAdd = 2`, `kContainRemove = 3`, `kContainCombine = 4` (verified against `Lugged` at `thief_2/gen.osm` `0x1002e8e0`). Note `Container.Add` in Remastered takes `(obj, container, flags, combine)` or `(obj, container)`.
- **Single-use linksets**: `Link.GetAll(...)` returns a single-pass linkset iterator; iterating the same variable twice throws `foreach used multiple times on a linkset instance`. Call `Link.GetAll(...)` fresh per loop or copy links into an array before `Link.Destroy(link)`.
- **`Phantom` visibility lifecycle (`thief_2/gen.osm` `0x1001d460..0x1001dc40`)**: Thief II phantom creatures (`miss10.mis`, 12 instances) spawn with `HasRefs = FALSE` and `RenderAlpha = 0.0`. `"PhantomBegin"` teleports to `Route` target (or `AI_IdleOrgn` location/facing), sets `HasRefs = true` and `RenderAlpha = 0.0`, and steps `RenderAlpha` by `+0.05` every `0.1s` up to `0.5`; `"PhantomEnd"` steps `-0.05` every `0.1s` back to `0.0` before setting `HasRefs = false`.

---

## KEX FM packaging, media & unshadowing rules

| Asset / Rule | Specification | Notes |
|---|---|---|
| **Archive format** | `fms/<name>.kpf`, `100% ZIP_STORED` | Enforce unique case-insensitive lowercase paths (`0` duplicates). |
| **Cutscene / briefing video** | VP9 + Opus `.webm` (`movies/*.webm`) | Transcode original `.avi` videos (Hotfix #1 `1.1.2` fixed FM videos stopping after a few seconds of playback). |
| **Campaign badge** | `campaignimage.png` at `347×187` | Aspect-fit from `intrface/english/main_1.pcx` instead of raw `Main.pcx`. |
| **Mission select cards** | `menu/miss/miss*.png` at `264×198` | Seek past opening quote card / fade-in (`~27s+`, not `00:00:03`). |
| **FM config (`fm.cfg`)** | Omit `starting_mission` and `starting_mission_id` | Both override `thief.start_game` Mission Select and leak across `thief.load_campaign()` switches; rely on `strings/missflag.str` plus optional `mission_map` (see [FM overrides & mod loading](Research-FM-Overrides-and-Mod-Loading#fmcfg-starting_mission-override-and-thiefload_campaign-leakage)). |

- **Remaster asset unshadowing**:
  - Because files bundled inside an active `fms/<fm>.kpf` take VFS precedence over `mods/*.kpf`, `thiefee.kpf`, and `thief.kpf` (see [FM overrides & mod loading](Research-FM-Overrides-and-Mod-Loading)), keeping stock Thief II copies in an FM shadows Remastered fonts, strings, models, and audio mods. Stripping overlapping Remaster fonts (`*.fon` matching `thiefee.kpf`), non-mission UI `.str` files (preserving `debrief.str`, `loadout.str`, and `miss*/`), `books/*/bookr.bin`, HD models (`mesh/*`, `obj/*.bin`), identical `thief.kpf`/`mods/thiefee.kpf` entries, and byte/waveform-identical shared SFX (`snd/sfx/bj_body1.wav`) lets Remastered HD assets and audio mods work automatically.
- **Language-subdirectory & `snd/` basename unshadowing**:
  - Classic Thief II FMs typically place replacement audio, books, and strings at language-neutral paths (`snd/Mech4/mc41104B.wav`, `snd/Garrett/gar0100.wav`, `intrface/debrief.str`) or alternate `snd/` subdirectories (`snd/Karras/gar0101.wav`), whereas Thief II `.crf` archives (`snd.crf`, `intrface.crf`, `strings.crf`) and Remastered's `thief.kpf` / `thiefee.kpf` store vanilla files under `<dir>/<lang>/` (`english/`, `french/`, `german/`).
  - Because KEX resolves `<dir>/<lang>/<file>` ahead of `<dir>/<file>` and Dark Engine indexes `snd/` samples globally by filename across subdirectories, FM converters must strip colliding Thief II base `<dir>/<lang>/<file>` entries and same-basename `snd/` audio files, and mirror FM replacements onto matching `thief.kpf` / `thiefee.kpf` language paths (such as `snd/garrett/english/garbrea1.wav` and `intrface/english/debrief.str`) while leaving protected Remaster menu UI strings in `thiefee.kpf` (`newgame.str`, `main.str`, `options.str`, `sim.str`, etc.) untouched.
- **Subtitle pruning for merged Thief II FMs**:
  - Staging T2Fix's `subtitles/` directory into an FM `.kpf` brings in official campaign cutscene subtitles (`MOVIES.SUB`, `MOVIE_B01..CS16.SRT`) and `SUBTITLES.SUB` (`4,089` `Sub`/`MultiSub` entries). Even after removing shadowed vanilla `.wav` files, KEX matches FM replacement audio filenames (`MC41104B`, `GAR0100`, `GAR0101`, `KAR1601D`, etc.) against `SUBTITLES.SUB` and displays vanilla Thief II campaign subtitles over custom FM dialogue.
  - Exclude official campaign movie subtitles (`movies.sub`, `movie_*.srt`) from FM packages and strip `Sub` / `MultiSub` blocks from non-FM base `subtitles/*.sub` files for every sound stem overridden by the FM, preserving FM-supplied `.sub` files and un-overridden vanilla AI bark subtitles.

---

## See also

- [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading)
- [Native 64-bit OSM ABI & script loading](Research-Native-64bit-OSM-ABI-and-Script-Loading)
- [Remastered character materials, textures, and OG color comparison](Research-Character-Materials-and-Color-Grading)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
- [Subtitles, `.SUB` lookup tables, and `base.kpf` localization](Research-Subtitles-and-Localization)
