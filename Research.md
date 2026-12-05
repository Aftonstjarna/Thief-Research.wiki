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
