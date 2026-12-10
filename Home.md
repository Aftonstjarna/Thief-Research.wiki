# Thief: The Dark Project Remastered Wiki

Reverse-engineering discoveries, engine mechanics, mission audits, and
standalone KEX/NewDark mods for *Thief: The Dark Project Remastered*.

## Research & engine mechanics

- [Research notes](Research) — methodology and index of verified engine/mission findings.
- [Detection mechanics and the Ghost achievement](Research-DETECTION-AND-GHOST-ACHIEVEMENT) — `DrAchDetected`, `AchPlayerDetected` disassembly, end-level stats, and `TTDPR_GHOST` unlock gates.
- [Detection triggers, conversations, and creature audit](Research-DETECTION-TRIGGERS-AND-CREATURES) — every event, NPC conversation (`Abort >= 3`), non-hostile `Creature`, security camera, and exemption across `miss1`–`miss17`.
- [FM overrides, mod loading order, and uber_mod_path](Research-FM-OVERRIDES-AND-MOD-LOADING) — Dark Engine search order, `MountAllMods` / `modinfo.json` disassembly, `./res` and `cam_mod.ini` `uber_mod_path` overrides, switching FM translations in the Mods menu after a one-time config edit, and `$kexlang` behavior.
- [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBAR-AND-DARKOVERLAY) — `hide_maxed_hpbar` status, `cHPBar` / `cStatusBar` geometry, `shield2.bin` structure, and `DarkOverlay` / `TOverlay` Squirrel APIs.
- [First-person camera, vertical pitch, and head-offset mechanics](Research-FIRST-PERSON-CAMERA-AND-PITCH) — `CameraUpdate` / `PhysPlayerCameraOffset` disassembly, `eyeloc` and `.cfg` camera options, `cPlayerMotion` submodel offsets, and Squirrel/native neck-pivot modding paths.
- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-CFG-PERSISTENCE-AND-RMLUI-CONFIG) — three config stores, why console `set` skips `cam_user.cfg`, `g_region` startup persistence, RmlUi `Update()` hazards, bare-flag checks, `inv_enabled`, and `highlight_level` findings.
- [Thief II FM compatibility & KEX engine quirks](Research-THIEF2-FM-COMPATIBILITY-AND-ENGINE-QUIRKS) — 32-bit BGRA `.dds` and recursive `SetObjScripts` crashes, `++Receptron` / radius raycast defaults, `gen-windows-x86_64.dll` vs. `gen.osm` differences, `cScrMsg` `userdata` quirks, and FM packaging/unshadowing rules.
- [Subtitles, `.SUB` lookup tables, and `base.kpf` localization](Research-SUBTITLES-AND-LOCALIZATION) — `thiefee.kpf` and `thief-ttm.kpf` `.SUB` mappings, `base.kpf/localization/loc_*.txt` sections, `$` token resolution and literal text fallback in `Thief1Remastered.exe`, `movies/*.srt` subtitles, and extraction quirks.
- [Remastered character materials, textures, and OG color comparison](Research-CHARACTER-MATERIALS-AND-COLOR-GRADING) — measured OG vs. Remaster character luminance and saturation comparison, `specular_special` / `env_def` material stack analysis, and `mesh/*.bin` texture pairing inventory.
- [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-NON-VANILLA-SETTINGS-AND-MOVEMENT-BINDS) — all 32 config settings and 6 keybinds exposed by `ae-mcm.kpf` beyond the vanilla menus, plus the compiled `+walk` / `+runon` / `creepon` movement alias table in `Thief1Remastered.exe`.
- [Squirrel cheats, physics control, and AI suppression](Research-SQUIRREL-CHEATS-PHYSICS-AND-AI-CONTROL) — engine cheat gates (`noclip`, `unfly`, `aiawareofplayer` / `ai_aware_of_player`), `Property.Set` / `PhysState` / `sLink` / `HandleKey` Squirrel quirks, and achievement-safe sandbox patterns (`ae_dt.kpf`).

## Mods & configuration

- [Mods, KEX packaging, and config paths](Mods) — all 9 standalone `.kpf` mods, Squirrel `IDarkOverlayHandler` notes, Proton config paths, and mission skip bindings in `user.bnd`.

---

> [!NOTE]
> Findings and documentation in this wiki were compiled from direct binary,
> gamesys, and mission inspection with AI assistance.
