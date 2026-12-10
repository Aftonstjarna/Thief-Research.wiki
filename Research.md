> [Home](Home) · Research

# Research notes

Reverse-engineering notes, binary disassembly observations, gamesys schema
inspections, and mission-wide audits for *Thief: The Dark Project Remastered*.

## Verification methodology

All findings in these notes are verified directly against the installed game
binaries, archives, gamesys, and mission files:

- **Engine & achievements**: `Thief1Remastered.exe`, `base.kpf` (`achievements.json`, `defaults/cam_mod.ini`, `menu/post_stats.rml`, `localization/loc_english.txt`)
- **OSM script handlers**: `gen-windows-x86_64.dll` (`cScr_AchPlayerDetected`, `cScr_AchStealHammerDetected`)
- **Gamesys & mission databases**: `thiefee.kpf` (`dbmods/ND-achievement.dml`, `dbmods/miss10.mis/miss10_ach.dml`, `sq_scripts/defines/*`), `mods/t1fixed.kpf` (`t1fdark.gam`, `miss1.mis`–`miss17.mis`, `*.mis.dml`)

## Index

- [Detection mechanics and the Ghost achievement](Research-DETECTION-AND-GHOST-ACHIEVEMENT) — `DrAchDetected` quest variable lifecycle, `AchPlayerDetected::OnAlertness` disassembly, end-level `Detected?` stat, and Steam `TTDPR_GHOST` gates.
- [Detection triggers, conversations, and creature audit](Research-DETECTION-TRIGGERS-AND-CREATURES) — all 8 triggering events, Bafford front-gate guard analysis, `Abort >= 3` conversations, non-hostile `Creature`s, security cameras, and exemptions across `miss1`–`miss17`.
- [FM overrides, mod loading order, and uber_mod_path](Research-FM-OVERRIDES-AND-MOD-LOADING) — `BuildModPaths` priority order, `MountMod` / `MountAllMods` VFS mounting, `mod_*` commands and `modinfo.json` limits, `./res` and `uber_mod_path` strategies (including switching FM translations in the Mods menu after a one-time `cam_mod.ini` edit), and `$kexlang` fallback.
- [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBAR-AND-DARKOVERLAY) — `hide_maxed_hpbar` absence in KexDark, `cHPBar` / `cAirBar` descriptors, `shield2.bin` layout, and `DarkOverlay` / `TOverlay` Squirrel rendering rules.
- [First-person camera, vertical pitch, and head-offset mechanics](Research-FIRST-PERSON-CAMERA-AND-PITCH) — `CameraUpdate`, `PhysPlayerCameraOffset`, `eyeloc` / `.cfg` camera variables, `cPlayerMotion` offset table, and `Physics.PlayerMotionSetOffset` / native hook options.
- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-CFG-PERSISTENCE-AND-RMLUI-CONFIG) — `kexengine.cfg` / `cam_user.cfg` / `user.bnd` split, why console `set` zeroes save priority, `g_region` startup persistence (and FM `modscript.lua` shadowing), bare-flag booleans, `inv_enabled`, hardcoded `highlight_level` behavior, and RmlUi `Update()` re-entry/UAF hazards (`0x140886b60` / `0x140ae927f`).
- [Thief II FM compatibility & KEX engine quirks](Research-THIEF2-FM-COMPATIBILITY-AND-ENGINE-QUIRKS) — 32-bit BGRA `.dds` & recursive `SetObjScripts` crashes, `++Receptron` & radius raycast defaults, `gen-windows-x86_64.dll` vs. `gen.osm` (`TrapFlags`, `Don't Inherit`, `Phantom`, `NDPlayer`), `cScrMsg` `userdata` quirks, and KEX `.kpf` FM packaging/unshadowing rules.
- [Subtitles, `.SUB` lookup tables, and `base.kpf` localization](Research-SUBTITLES-AND-LOCALIZATION) — `subtitles/*.SUB` lookup tables (`thiefee.kpf`, `fms/thief-ttm.kpf`), `base.kpf/localization/loc_*.txt` sections, `$` token resolution and literal text fallback in `Thief1Remastered.exe`, `movies/*.srt` cutscene subtitles, config vars, and extraction notes.
- [Remastered character materials, textures, and OG color comparison](Research-CHARACTER-MATERIALS-AND-COLOR-GRADING) — measured OG vs. Remaster luminance and saturation breakdown, the 6-pass `specular_special` / `env_def` washout math, and `mesh/*.bin` OG-to-remaster texture inventory.
- [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-NON-VANILLA-SETTINGS-AND-MOVEMENT-BINDS) — complete table of the 32 settings and 6 keybinds in `ae-mcm.kpf` not shown in vanilla `base.kpf` menus, vanilla overlap notes, and `Thief1Remastered.exe` movement command aliases (`+walk`, `+runon`, `+creepon`, `+walkslow`).
- [Squirrel cheats, physics control, and AI suppression](Research-SQUIRREL-CHEATS-PHYSICS-AND-AI-CONTROL) — engine cheat gates (`noclip`, `unfly`, `aiawareofplayer` / `ai_aware_of_player`), `Property.Set` / `PhysState` / `sLink` / `HandleKey` Squirrel quirks, and achievement-safe Godmode/Noclip/AI Disable patterns (`ae_dt.kpf`).
