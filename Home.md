# Thief: The Dark Project Remastered Wiki

Encyclopedia of verified engine mechanics, gamesys data, mission audits, and standalone KEX/NewDark mods for *Thief: The Dark Project Remastered*.

| Quick Reference | Details |
|---|---|
| **Navigation** | [Master Research Index](Research) · [Mods & KEX Config](Mods) |
| **Game Binaries & Archives** | `Thief1Remastered.exe`, `gen-windows-x86_64.dll`, `base.kpf`, `thief.kpf`, `thiefee.kpf`, `mods/t1fixed.kpf` |
| **Proton Config Path** | `.../compatdata/4200960/pfx/drive_c/users/steamuser/Saved Games/Nightdive Studios/Thief Remastered/` |

---

## Gameplay, AI, and Stealth

| Article | Summary |
|---|---|
| [AI senses, vision cones, and creature profiles](Research-AI-SENSES-AND-CREATURE-PROFILES) | `AI_AwareCap`, `AI_Sloth`, `AI_Vision`, `AI_Hearing`, `AI_VisDesc` cones, complete `dark.gam` creature matrix, zombie awareness decay, and vanilla vs. `t1fixed.kpf` burricks. |
| [Detection mechanics and the Ghost achievement](Research-DETECTION-AND-GHOST-ACHIEVEMENT) | `DrAchDetected` quest variable lifecycle, `AchPlayerDetected::OnAlertness` disassembly, end-level `Detected?` stat, and Steam `TTDPR_GHOST` gates. |
| [Detection triggers, conversations, and creature audit](Research-DETECTION-TRIGGERS-AND-CREATURES) | Every detection trigger, Bafford front-gate guards, `Abort >= 3` conversations, non-hostile `Creature`s, security cameras, and exemptions across `miss1`–`miss17`. |
| [Squirrel cheats, physics control, and AI suppression](Research-SQUIRREL-CHEATS-PHYSICS-AND-AI-CONTROL) | Engine context and cheat gates (`[0x140f6da00]`, `0x14f71eb00`, `noclip`, `unfly`, `aiawareofplayer`), Squirrel API quirks, and achievement-safe sandbox patterns (`ae_dt.kpf`). |

---

## Engine, Camera, HUD, and Media

| Article | Summary |
|---|---|
| [First-person camera, vertical pitch, and head-offset mechanics](Research-FIRST-PERSON-CAMERA-AND-PITCH) | `CameraUpdate` and `PhysPlayerCameraOffset` disassembly, `eyeloc` / `.cfg` camera options, `cPlayerMotion` submodel offsets, and neck-pivot modding paths. |
| [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBAR-AND-DARKOVERLAY) | `hide_maxed_hpbar` status, `cHPBar` / `cStatusBar` geometry, `shield2.bin` layout, and `DarkOverlay` / `TOverlay` Squirrel rendering rules. |
| [Remastered character materials, textures, and OG color comparison](Research-CHARACTER-MATERIALS-AND-COLOR-GRADING) | Measured OG vs. Remaster character luminance and saturation comparison, `specular_special` / `env_def` material stack analysis, and `mesh/*.bin` texture inventory. |
| [Subtitles, `.SUB` lookup tables, and `base.kpf` localization](Research-SUBTITLES-AND-LOCALIZATION) | `thiefee.kpf` and `fms/thief-ttm.kpf` `.SUB` mappings, `base.kpf/localization/loc_*.txt` sections, `$` token resolution, `movies/*.srt` subtitles, and extraction quirks. |

---

## Configuration and Modding

| Article | Summary |
|---|---|
| [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-CFG-PERSISTENCE-AND-RMLUI-CONFIG) | Three config stores, why console `set` skips `cam_user.cfg`, `g_region` startup persistence, RmlUi `Update()` UAF hazards, bare-flag checks, `inv_enabled`, and `highlight_level`. |
| [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-OVERRIDES-AND-MOD-LOADING) | `BuildModPaths` priority order, `MountAllMods` / `modinfo.json` limits, `./res` and `uber_mod_path` overrides, switching FM translations in the Mods menu, and `$kexlang` behavior. |
| [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-NON-VANILLA-SETTINGS-AND-MOVEMENT-BINDS) | All 32 config settings and 6 keybinds exposed by `ae-mcm.kpf` outside vanilla menus, plus the compiled `+walk` / `+runon` / `creepon` alias table in `Thief1Remastered.exe`. |
| [Squirrel runtime, services, and overlay API](Research-SQUIRREL-RUNTIME-AND-API) | All 42 bound Squirrel services (`DarkUI` / `DrkInv` addresses), `Property` / `sLink` / `cScrMsg` quirks, `IDarkOverlayHandler` / `TOverlay` rendering, and script packaging rules. |
| [Thief II FM compatibility & KEX engine quirks](Research-THIEF2-FM-COMPATIBILITY-AND-ENGINE-QUIRKS) | 32-bit BGRA `.dds` and recursive `SetObjScripts` crashes, `++Receptron` / radius raycast defaults, `gen-windows-x86_64.dll` vs. `gen.osm`, `cScrMsg` `userdata`, and FM packaging rules. |

---

## Mods and Setup

| Article | Summary |
|---|---|
| [Mods, KEX packaging, and config paths](Mods) | Alphabetical catalog of all 9 standalone `.kpf` mods, Squirrel `IDarkOverlayHandler` notes, Proton config paths, and `user.bnd` mission skip bindings. |

---

> [!NOTE]
> Findings and documentation in this wiki were compiled from direct binary,
> gamesys, and mission inspection with AI assistance.
