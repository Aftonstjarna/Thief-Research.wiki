> [Home](Home) · Master Index

# Research master index

Complete categorized catalog of verified disassembly notes, gamesys schemas, mission audits, and KEX/NewDark modding references for *Thief: The Dark Project Remastered*.

**Categories:** [Gameplay, AI, and Stealth](#gameplay-ai-and-stealth) · [Engine, Camera, HUD, and Media](#engine-camera-hud-and-media) · [Configuration and Modding](#configuration-and-modding) · [Mods and Setup](#mods-and-setup) · [Verification methodology](#verification-methodology)

---

## Gameplay, AI, and Stealth

| Article | Scope | Key Sources / Symbols |
|---|---|---|
| [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles) | `AI_AwareCap`, `AI_Sloth`, `AI_Vision`, `AI_Hearing`, `AI_VisDesc`, `AI_BlkVis`, complete `dark.gam` creature matrix, zombie awareness decay, and vanilla vs. `t1fixed.kpf` burricks | `dark.gam`, `t1fdark.gam`, `0x1403c136f`, `0x140f39d60`, `0x14040ce60`, `0x1419d13d0` |
| [BreathSim, drowning, body carry, and the Strange Bedfellows raft](Research-BreathSim-Drowning-and-Strange-Bedfellows-Raft) | `BreathSimUpdateFrame` drowning math, `BreathConfig` / `AirSupply` profiles, body carry in water, and *Strange Bedfellows* High Priest & raft audit | `Thief1Remastered.exe`, `miss13-windows-x86_64.dll`, `0x140449cb0`, `LiftBodies.nut` |
| [Combat backstabs, arrow sticking, and mission stats](Research-Combat-Backstabs-Arrow-Sticking-and-Stats) | `DARKCOMBAT` sneak-attack `5×` multiplier, `CollisionStick::ShouldStick` & `P$CanAttach` table, and `DrS*` / shop stat hooks | `Thief1Remastered.exe`, `gen-windows-x86_64.dll`, `dark.gam`, `0x14044a880` |
| [Detection mechanics and the Ghost achievement](Research-Detection-and-Ghost-Achievement) | `DrAchDetected` quest variable lifecycle, `AchPlayerDetected::OnAlertness` disassembly, end-level `Detected?` stat, Steam `TTDPR_GHOST` gates, and `TTDPR_THE_REAL_TRICKSTER` (`ConsRitual` / `MaxAlertness`) | `gen-windows-x86_64.dll`, `miss14-windows-x86_64.dll`, `ND-achievement.dml`, `post_stats.rml` |
| [Detection triggers, conversations, and creature audit](Research-Detection-Triggers-and-Creatures) | All 9 triggering events, Bafford front-gate & *Assassins* alert-lock case studies, `Abort >= 3` conversations, non-hostile `Creature`s, cameras, and exemptions across `miss1`–`miss17` | `t1fdark.gam`, `miss1.mis`–`miss17.mis`, `M-ZombiePossum` |
| [Footsteps, surface materials, and AI sound propagation](Research-Footsteps-Materials-and-Sound-Propagation) | `AISNDTWK` / `AIHearStat` thresholds, `SchAttFac` scaling, speed and landing volume scaling, exact hearing ranges by material, `P$Fungus` moss muffling, and *Thief 1* vs. *Thief II* noisemaker arrow mechanics | `Thief1Remastered.exe`, `FEET.SCH`, `P$SchAttFac`, `0x1403ac740`, `0x1403c1a30` |
| [Physics bash damage, thrown hammers, and the Holy Symbol](Research-Physics-Bash-Damage-Hammers-and-Holy-Symbol) | `BASH` / `BashFactor` / `BashParams` collision damage pipeline, thrown hammer kills on Haunts, and `CeremonialHammer` (`cScr_HolySymbol`) behavior | `Thief1Remastered.exe`, `miss11-windows-x86_64.dll`, `0x14045cb90`, `cScr_HolySymbol` |
| [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control) | Context bitmask `[0x140f6da00]` vs. cheat gate (`0x14f71eb00` / `0x14f721c80`), original Thief / Dark Engine console command compatibility table (FullBright / lighting, cheats, AI, quests), Squirrel API quirks, `M-DtAiDisabled` metaprop suppression, and save-safe tool suspension | `Thief1Remastered.exe`, `base.kpf`, `thiefee.kpf`, `ae_dt.kpf` |

---

## Engine, Camera, HUD, and Media

| Article | Scope | Key Sources / Symbols |
|---|---|---|
| [Dormant multiplayer stack, New Sky, and engine bugs](Research-Dormant-Multiplayer-and-Engine-Bugs) | Dormant SS2R / Dark Engine multiplayer gates, ghost timing, AI handoff, engine crashes, mocap velocity, and Thief II New Sky tag blocks | `Thief1Remastered.exe`, `cNetManager`, `GhostLoop`, `SKYOBJVAR` |
| [First-person camera, vertical pitch, and head-offset mechanics](Research-First-Person-Camera-and-Pitch) | `CameraUpdate`, `PhysPlayerCameraOffset`, `eyeloc` / `.cfg` camera variables, `cPlayerMotion` offset table, `cPlayerMode` height scales & crouch detection, and `Physics.PlayerMotionSetOffset` / native hook options | `0x140538930`, `0x1404fa0e0`, `0x140f74010`, `0x140f2f2c0` |
| [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay) | `hide_maxed_hpbar` status in KexDark, `cHPBar` / `cAirBar` descriptors, `shield2.bin` layout, and `DarkOverlay` / `TOverlay` Squirrel rendering rules | `Thief1Remastered.exe`, `thief.kpf`, `IDarkOverlayHandler` |
| [Remastered character materials, textures, and OG color comparison](Research-Character-Materials-and-Color-Grading) | Measured OG vs. Remaster luminance and saturation breakdown, 6-pass `specular_special` / `env_def` washout math, and `mesh/*.bin` texture inventory | `thief.kpf`, `thiefee.kpf`, `ae_c3.kpf`, `ae_neg.kpf` |
| [Subtitles, `.SUB` lookup tables, and `base.kpf` localization](Research-Subtitles-and-Localization) | `subtitles/*.SUB` lookup tables (`thiefee.kpf`, `fms/thief-ttm.kpf`), `base.kpf/localization/loc_*.txt` sections, `$` token fallback, `movies/*.srt` subtitles, FM `.SUB` pruning, and `langhook` language injection | `Thief1Remastered.exe`, `base.kpf`, `thiefee.kpf` |

---

## Configuration and Modding

| Article | Scope | Key Sources / Symbols |
|---|---|---|
| [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config) | `kexengine.cfg` / `cam_user.cfg` / `user.bnd` split, why console `set` skips `cam_user.cfg`, `g_region` persistence, bare-flag booleans, and RmlUi `Update()` UAF hazards | `thief.save_config()`, `shock2_mods`, `0x140886b60`, `0x140ae927f` |
| [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading) | `BuildModPaths` priority order, `MountMod` / `MountAllMods` VFS mounting, `modinfo.json` limits, `./res`, `uber_mod_path`, and `langhook` overrides, `fm.cfg` leakage, `$kexlang` precedence, and Steam vs. GOG/Heroic `1.1.7352.0` parity | `0x1404a34fb`, `campaigninfo.json`, `cam_mod.ini` |
| [Native 64-bit OSM ABI & script loading](Research-Native-64bit-OSM-ABI-and-Script-Loading) | Win64 `ScriptModuleInit`, 16-byte `sMultiParm`, `IScriptMan` / `IQuestSrv` / `IDarkUISrv` slots, `LoadNativeModule` `extracted_osm` bug, `dbmods` `#script` quirk, `DarkActionWheel` vtable hooks, and Steam vs. GOG RVA shifts & AOB scanning | `0x1409be4d0`, `0x1409bda20`, `0x140969e20`, `0x14048d550` |
| [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-Non-Vanilla-Settings-and-Movement-Binds) | All 32 settings and 6 keybinds in `ae-mcm.kpf` absent from vanilla `base.kpf` menus, `+walk` / `+runon` / `creepon` movement aliases, and controller analog movement & creep (`g_newGamepad`, `cl_joymovesensitivity`, `cPlayerMovement`) | `local/menu/lua/mcm_registry.lua`, `base.kpf`, `defaults/dark.bnd`, `Thief1Remastered.exe` |
| [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API) | Consolidated 42 bound Squirrel services (`DarkUI` / `DrkInv`), `Property` / `sLink` / `cScrMsg` / class-order quirks, `IDarkOverlayHandler` / `TOverlay` rules, and script packaging | `0x140f33aa0`, `0x140f339f0`, `IDarkOverlayHandler` |
| [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks) | 32-bit BGRA `.dds` & recursive `SetObjScripts` crashes, `++Receptron` & radius raycast defaults, `miss01`–`miss16` `VictoryCheck` shadowing, retail `gen.osm` / `miss8.osm` parity, HD model/particle/automap fixes, language unshadowing, and FM subtitle pruning | `0x1409cc629`, `0x140966de0`, `0x14039ffe0`, `convict` |

---

## Mods and Setup

| Article | Scope | Key Sources / Symbols |
|---|---|---|
| [Mods, KEX packaging, and config paths](Mods) | Catalog of all 13 standalone `.kpf` mods, Squirrel `IDarkOverlayHandler` patterns, Steam Proton and GOG/Heroic Wine config directories, and `user.bnd` mission skip bindings | `mods/ae_*.kpf`, `mods/ae-mcm.kpf`, `local/menu/` |

---

## Verification methodology

All findings across this wiki come from direct inspection of the installed game binaries, archives, gamesys databases, and mission files:

| Layer | Verified Sources |
|---|---|
| **Engine & UI** | `Thief1Remastered.exe`, `base.kpf` (`achievements.json`, `defaults/*`, `menu/*.rml`, `menu/lua/*.lua`, `localization/loc_*.txt`) |
| **Native Scripts & Movies** | `gen-windows-x86_64.dll` (`cScr_AchPlayerDetected`, `cScr_AchStealHammerDetected`), `miss11-windows-x86_64.dll` (`cScr_HolySymbol`), `miss13-windows-x86_64.dll` (`cScr_Curate`), `miss14-windows-x86_64.dll` (`ConsRitual`), `movies/*.srt` |
| **Gamesys & Missions** | `thief.kpf` (`dark.gam`, `miss*.mis`), `thiefee.kpf` (`dbmods/*`, `subtitles/*`, `sq_scripts/*`), `mods/t1fixed.kpf` (`t1fdark.gam`, `miss1.mis`–`miss17.mis`) |

Binary offsets across most tables in this wiki were verified against launch build `1.1.7314` (`buildid 27108750`, SHA-256 `6b15368b15c6a1309c4f10e050bd558e218072e7021e26f43415090ae036f31c`). Hotfix #1 (`1.1.2` / `1.1.7352.0`) was additionally verified locally on both Steam (`buildid 27330325`, `22,874,112` bytes, SHA-256 `794f41e73f0d978f94ad6b999a14a49d8ffa7af04c073c0ed617ae36a0176c1f`, with the SteamStub `.bind` section removed) and GOG (Game ID `1477689565`, `22,303,744` bytes, SHA-256 `110949757c199592f6d55d486ce6c93a8481723fd99783abdd1a50881ac41680`) for the `1.1.2` changes (`mod_path` dynamic buffer fix, `sound_lowpass_filter`, and still-present `modimage.png` / `decoration_handler` bugs), `AI_BlkVis`, `cPlayerMode`, and Steam vs. GOG RVA parity.
