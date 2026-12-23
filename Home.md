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
| [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles) | `AI_AwareCap`, `AI_Sloth`, `AI_Vision`, `AI_Hearing`, `AI_VisDesc` cones, complete `dark.gam` creature matrix, zombie awareness decay, and vanilla vs. `t1fixed.kpf` burricks. |
| [BreathSim, drowning, body carry, and the Strange Bedfellows raft](Research-BreathSim-Drowning-and-Strange-Bedfellows-Raft) | `BreathSimUpdateFrame` drowning pipeline, `BreathConfig` / `AirSupply` creature profiles, carrying bodies in water, and *Strange Bedfellows* High Priest & raft mechanics across versions. |
| [Combat backstabs, arrow sticking, and mission stats](Research-Combat-Backstabs-Arrow-Sticking-and-Stats) | Sneak-attack `DARKCOMBAT` `5×` multiplier (`0x14044a880`), `CollisionStick::ShouldStick` & `P$CanAttach` material rules, and `DrS*` / shop quest variable hooks. |
| [Detection mechanics and the Ghost achievement](Research-Detection-and-Ghost-Achievement) | `DrAchDetected` quest variable lifecycle, `AchPlayerDetected::OnAlertness` disassembly, end-level `Detected?` stat, Steam `TTDPR_GHOST` gates, and `TTDPR_THE_REAL_TRICKSTER` (`ConsRitual` / `MaxAlertness` in `miss14-windows-x86_64.dll`). |
| [Detection triggers, conversations, and creature audit](Research-Detection-Triggers-and-Creatures) | Every detection trigger, Bafford front-gate guards, `Abort >= 3` conversations, non-hostile `Creature`s, security cameras, and exemptions across `miss1`–`miss17`. |
| [Footsteps, surface materials, and AI sound propagation](Research-Footsteps-Materials-and-Sound-Propagation) | `AISNDTWK` / `AIHearStat` thresholds, `SchAttFac` scaling, dynamic speed and landing volume offsets, exact hearing distances by surface material, `P$Fungus` moss muffling, and *Thief 1* vs. *Thief II* noisemaker arrows. |
| [Physics bash damage, thrown hammers, and the Holy Symbol](Research-Physics-Bash-Damage-Hammers-and-Holy-Symbol) | `BASH` / `BashFactor` / `BashParams` collision damage math, why regular `Warhammer` / `ShortHammer` props kill Haunts, and `CeremonialHammer` (`cScr_HolySymbol`) disassembly. |
| [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control) | Engine context and cheat gates (`[0x140f6da00]`, `0x14f71eb00` / `0x14f721c80`), original Thief / Dark Engine console command compatibility table (FullBright / lighting, cheats, AI, quests), Squirrel API quirks, `M-DtAiDisabled` metaprop suppression, and save-safe tool suspension (`ae_dt.kpf`). |

---

## Engine, Camera, HUD, and Media

| Article | Summary |
|---|---|
| [Dormant multiplayer stack, New Sky, and engine bugs](Research-Dormant-Multiplayer-and-Engine-Bugs) | Dormant SS2R / Dark Engine networking gates, ghost timing & AI handoff, box-model/conversation crashes, mocap speed scale, and Thief II New Sky tag blocks. |
| [First-person camera, vertical pitch, and head-offset mechanics](Research-First-Person-Camera-and-Pitch) | `CameraUpdate` and `PhysPlayerCameraOffset` disassembly, `eyeloc` / `.cfg` camera options, `cPlayerMotion` submodel offsets, and neck-pivot modding paths. |
| [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay) | `hide_maxed_hpbar` status, `cHPBar` / `cStatusBar` geometry, `shield2.bin` layout, and `DarkOverlay` / `TOverlay` Squirrel rendering rules. |
| [Remastered character materials, textures, and OG color comparison](Research-Character-Materials-and-Color-Grading) | Measured OG vs. Remaster character luminance and saturation comparison, `specular_special` / `env_def` material stack analysis, and `mesh/*.bin` texture inventory. |
| [Subtitles, `.SUB` lookup tables, and `base.kpf` localization](Research-Subtitles-and-Localization) | `thiefee.kpf` and `fms/thief-ttm.kpf` `.SUB` mappings, `base.kpf/localization/loc_*.txt` sections, `$` token resolution, `movies/*.srt`, FM subtitle pruning, and `langhook` language injection. |

---

## Configuration and Modding

| Article | Summary |
|---|---|
| [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config) | Three config stores, why console `set` skips `cam_user.cfg`, `g_region` startup persistence, RmlUi `Update()` UAF hazards, bare-flag checks, `inv_enabled`, and `highlight_level`. |
| [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading) | `BuildModPaths` priority order, `MountAllMods` / `modinfo.json` limits, `./res`, `uber_mod_path`, and `langhook` overrides, switching FM translations, and `$kexlang` / `<dir>/<lang>/` precedence. |
| [Native 64-bit OSM ABI & script loading](Research-Native-64bit-OSM-ABI-and-Script-Loading) | Win64 `ScriptModuleInit`, 16-byte `sMultiParm`, `IScriptMan` / `IQuestSrv` / `IDarkUISrv` slots, `LoadNativeModule` `extracted_osm` bug, `dbmods` `#script` quirk, `DarkActionWheel` vtable hooks, and live Proton verification. |
| [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-Non-Vanilla-Settings-and-Movement-Binds) | All 32 config settings and 6 keybinds exposed by `ae-mcm.kpf` outside vanilla menus, the compiled `+walk` / `+runon` / `creepon` alias table, and controller analog movement & creep (`g_newGamepad`, `cl_joymovesensitivity`, `cPlayerMovement`) in `Thief1Remastered.exe`. |
| [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API) | All 42 bound Squirrel services (`DarkUI` / `DrkInv` addresses), `Property` / `sLink` / `cScrMsg` / class-order quirks, `IDarkOverlayHandler` / `TOverlay` rendering, and script packaging rules. |
| [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks) | 32-bit BGRA `.dds` and recursive `SetObjScripts` crashes, `++Receptron` / radius raycast defaults, `miss01`–`miss16` `VictoryCheck` shadowing, retail `gen.osm` / `miss8.osm` parity, HD model/particle/automap fixes, language unshadowing, and FM subtitle pruning. |

---

## Mods and Setup

| Article | Summary |
|---|---|
| [Mods, KEX packaging, and config paths](Mods) | Alphabetical catalog of all 13 standalone `.kpf` mods, Squirrel `IDarkOverlayHandler` notes, Steam Proton & GOG/Heroic config paths, and `user.bnd` mission skip bindings. |

---

> [!NOTE]
> Findings and documentation in this wiki were compiled from direct binary,
> gamesys, and mission inspection with AI assistance.
