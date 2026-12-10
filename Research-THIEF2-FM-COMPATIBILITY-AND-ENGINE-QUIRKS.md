> [Home](Home) · [Configuration and Modding](Research#configuration-and-modding) · Thief II FM Quirks

# Thief II FM compatibility & KEX engine quirks

Reverse-engineering notes, binary addresses, DML/property pitfalls, Squirrel runtime details, and native `.dll` vs. 32-bit `.osm` differences discovered while porting *Thief II: The Metal Age* into *Thief: The Dark Project Remastered* (`Thief1Remastered.exe`) as a `.kpf` FM package.

| At a Glance | Details |
|---|---|
| **Category** | [Configuration and Modding](Research#configuration-and-modding) |
| **Verified Against** | `Thief1Remastered.exe`, `gen-windows-x86_64.dll`, `thiefee.kpf`, `thief.kpf`, `thief_2/gen.osm` |
| **Key Targets** | `0x1409cc629` (`.dds`), `0x140966de0` (`SetObjScripts`), `++Receptron`, `StdTrap`, `convict`, `NDPlayer` |

---

## 1. Engine crashes & DML hazards

### Uncompressed 32-bit BGRA `.dds` crash (`0x1409cc629`)
- **Symptom**: Instant crash in `Thief1Remastered.exe` at `+0x9cc629` when loading Thief II `.dds` textures (often shipped via T2Fix / EP2) that use uncompressed 32-bit RGB/BGRA pixel formats (`PF_RGB` `0x40` without FourCC `0x04`, `bpp == 32`).
- **Fix**: Convert all `.dds` assets to lossless 8-bit RGBA `.png` during FM packaging.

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

## 2. Native 64-bit DLLs vs. 32-bit `gen.osm` & Squirrel runtime

### `sq_scripts/init.nut` shadowing
- Putting `sq_scripts/init.nut` inside an FM `.kpf` completely shadows `mods/thiefee.kpf/sq_scripts/init.nut`, breaking `NDPlayer`, `PlayerCore`, archetypes, UI overlays, and Remastered fixes. Keep `sq_scripts/init.nut` absent from FMs and place all FM scripts in custom-named `.nut` files (`sq_scripts/<name>.nut`), which the engine auto-loads.

### Missing Thief II `StdTrap` / `TrapFlags` in `gen-windows-x86_64.dll`
- Thief 1 Remastered's `gen-windows-x86_64.dll` is built on Thief 1's `gen.osm`, which lacks Thief II's unified `StdTrap` / `TrapFlags` bitmask handling (`Once = 0x01`, `Invert = 0x02`, `NoOn = 0x04`, `NoOff = 0x08`) on trap classes (`TrapRelay`, `TrapConverse`, `TrapPatrol`, `TrapRelease`, `TrapTeleporter`, `TrapSetQVar`, `TrapRequireAll`, `TrigFlicker`).
- For example, `RelayTrap` `316` in *Running Interference* has `TrapFlags = 7` (`Once | Invert | NoOn`) to invert `"TurnOff"` from the north basement torch into `"TurnOn"` for the starting guard conversation (`534`) and tutorial cue (`113`), and Soulforge `1679` requires `Once`. Native `TrapRelay` (`0x18000e680`) ignores `TrapFlags` and forwards raw `"TurnOff"`.
- **Workaround**: Override archetype traps carrying default `TrapFlags` (`Inverter`, `CreateTrap`) and any concrete mission object with `TrapFlags != 0` via fingerprinted DML (`"Don't Inherit" TRUE`) to `TrapFlags`-aware Squirrel subclasses, preserving any extra non-trap script slots (e.g., `VOSounds`).

### `Don't Inherit = TRUE` blocking native 64-bit base scripts
In Thief II's `dark.gam`, C++ scripts often subclassed another script in 32-bit `gen.osm` and therefore set `"Don't Inherit" = TRUE` on the Thief II archetype. When that subclass is re-implemented in Squirrel (extending `SqRootScript` rather than the C++ script), `"Don't Inherit" = TRUE` blocks the native parent script in `gen-windows-x86_64.dll`:
- `gaslights` (`-3364`): Blocks native `Extinguishable` (leaves `SelfIllum`, model-5 swap `CfgTweqModels`, `AmbientHacked`, and `~ParticleAttachement` unextinguished). Fix: set `"Don't Inherit" FALSE` on `gaslights` and let native `Extinguishable` handle extinguishing.
- `NumberButton` (`-2249`): Blocks native `StdButton` (`-447`) click sound (`"Event StateChange"`), `Locked` check, joint animation, and `"TurnOn"`. Fix: set `"Don't Inherit" FALSE` on `NumberButton` and let Squirrel `NumberButton` handle only `TrapQVar` updates.
- `HealingPotion` (`-2547`): Retail `TimedPotion` inherits C++ `EatFood`. In Squirrel, attaching native `"EatFood"` + `"CloneContactFrob"` alongside `"TimedPotion"` (`"Don't Inherit" FALSE`) restores potion consumption/healing.

### `Garrett` (`-2099`) slot-3 `PlayerCheatScript` & `NDPlayer`
- Thief II `dark.gam` fills all 4 `Scripts` slots on `Garrett` (`["Sanctifier", "CamReturn", "SecretSounds", "PlayerCheatScript"]`). Nightdive's `mods/thiefee.kpf` attempts to append `NDPlayer` via slot assignment and logs `Couldn't find an empty slot for script 'NDPlayer'` if slot 3 is occupied by nonexistent dev script `PlayerCheatScript`. Clearing slot 3 on `Garrett` allows `NDPlayer` to attach cleanly.

### Native AI behavior & `convict` parity
- `Thief1Remastered.exe` natively registers both `cAIDarkCameraBehaviorSet` (`"DarkCamera"` at `0x1404191d5`) and `cAIDarkTurretBehaviorSet` (`"Turret"` at `0x140419247`).
- `convict-windows-x86_64.dll` already handles Thief II goal quest variables (`GOAL_REVERSE_`, `GOAL_FINAL_`, `GOAL_BONUS_`, `GOAL_IRREVERSIBLE_`, `GOAL_OPTIONAL_`, `GOAL_SATISFIED_`).
- `miss11-windows-x86_64.dll` provides `HealingWaterFont` cleanly via `#script "miss11"` in `miss9.mis` and `miss16.mis`. Avoid loading `miss03` (`ExtractionZone` conflict) or `miss05` (`RamirezAlarm`).

### Squirrel API & C++ `userdata` quirks in `Thief1Remastered.exe`
- **42 bound Squirrel services** are registered around `0xf31000`–`0xf31400` in `.rdata`, including `DrkInv` (`CapabilityControl`, `AddSpeedControl`, `RemoveSpeedControl`), `DrkPowerups` (`TriggerWorldFlash`, `ObjTryDeploy`, `CleanseBlood`), `eEnvSoundLoc` (`kEnvSoundOnObj = 0`, `kEnvSoundAtObjLoc = 1`, `kEnvSoundAmbient = 2`), `Locked.IsLocked`, `Container`, `PGroup`, and `Listener`.
- **`cScrMsg` `userdata` `_get` vs. `in` operator**: `sFrobMsg` (`Frobber`, `Abort`, `SrcObjId`, `DstObjId`) and other C++ script message objects are bound as Squirrel `userdata` resolving fields through `_get`, not Squirrel tables. Expressions like `"Frobber" in message()` fail table-slot checks; use `try { local f = message().Frobber; } catch (e) {}` instead.
- **`Sound.PlayEnvSchema` vs. `PlaySchemaAtObject` & inventory `Enter` debounce**: `OnFrobInvEnd()` can fire twice in a single simulation tick when activated with `Enter` (debounce with `GetTime()` and check `message().Abort`). When `SignalWhistle` is frobbed from inventory, `Sound.PlaySchemaAtObject(self, "use_birdcall", player)` triggers `"use_birdcall"` reliably even where `PlayEnvSchema(..., "Event Activate", ...)` does not, and range checks (`WhistleCall`) must measure from the live `frobber` / `Player` position rather than the contained inventory item `self`.
- **`eContainEvent` constants**: `kContainQueryAdd = 0`, `kContainQueryCombine = 1`, `kContainAdd = 2`, `kContainRemove = 3`, `kContainCombine = 4` (verified against `Lugged` at `thief_2/gen.osm` `0x1002e8e0`). Note `Container.Add` in Remastered takes `(obj, container, flags, combine)` or `(obj, container)`.
- **Single-use linksets**: `Link.GetAll(...)` returns a single-pass linkset iterator; iterating the same variable twice throws `foreach used multiple times on a linkset instance`. Call `Link.GetAll(...)` fresh per loop or copy links into an array before `Link.Destroy(link)`.
- **`Phantom` visibility lifecycle (`thief_2/gen.osm` `0x1001d460..0x1001dc40`)**: Thief II phantom creatures (`miss10.mis`, 12 instances) spawn with `HasRefs = FALSE` and `RenderAlpha = 0.0`. `"PhantomBegin"` teleports to `Route` target (or `AI_IdleOrgn` location/facing), sets `HasRefs = true` and `RenderAlpha = 0.0`, and steps `RenderAlpha` by `+0.05` every `0.1s` up to `0.5`; `"PhantomEnd"` steps `-0.05` every `0.1s` back to `0.0` before setting `HasRefs = false`.

---

## 3. KEX FM packaging, media & unshadowing rules

- **Archive format**: FMs stored in `fms/<name>.kpf` must be **100% `ZIP_STORED`** with unique case-insensitive lowercase paths (`0` duplicates).
- **Movies & thumbnails**:
  - Original `.avi` files must be transcoded to VP9 + Opus `.webm` (`movies/*.webm`).
  - Campaign badge `campaignimage.png` renders at `347×187` (e.g., aspect-fitted from `intrface/english/main_1.pcx` rather than the raw `Main.pcx` menu screen).
  - Mission select cards (`menu/miss/miss*.png`) render at `264×198`; extracting briefing frames must seek past the opening quote card / fade-in (`~27s+`, not `00:00:03`).
- **Remaster asset unshadowing**:
  - Because files bundled inside an active `fms/<fm>.kpf` take VFS precedence over `mods/*.kpf`, `thiefee.kpf`, and `thief.kpf` (see [FM overrides & mod loading](Research-FM-OVERRIDES-AND-MOD-LOADING)), keeping stock Thief II copies in an FM shadows Remastered fonts, strings, models, and audio mods. Stripping overlapping Remaster fonts (`*.fon` matching `thiefee.kpf`), non-mission UI `.str` files (preserving `debrief.str`, `loadout.str`, and `miss*/`), `books/*/bookr.bin`, HD models (`mesh/*`, `obj/*.bin`), identical `thief.kpf`/`mods/thiefee.kpf` entries, and byte/waveform-identical shared SFX (`snd/sfx/bj_body1.wav`) lets Remastered HD assets and audio mods work automatically.

---

## See also

- [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-OVERRIDES-AND-MOD-LOADING)
- [Remastered character materials, textures, and OG color comparison](Research-CHARACTER-MATERIALS-AND-COLOR-GRADING)
- [Squirrel cheats, physics control, and AI suppression](Research-SQUIRREL-CHEATS-PHYSICS-AND-AI-CONTROL)
