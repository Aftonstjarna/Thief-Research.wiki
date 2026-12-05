# Thief: The Dark Project Remastered Wiki

Reverse-engineering discoveries, engine mechanics, mission audits, and
standalone KEX/NewDark mods for *Thief: The Dark Project Remastered*.

## Research & engine mechanics

- [Research notes](Research) — methodology and index of verified engine/mission findings.
- [Detection mechanics and the Ghost achievement](Research-DETECTION-AND-GHOST-ACHIEVEMENT) — `DrAchDetected`, `AchPlayerDetected` disassembly, end-level stats, and `TTDPR_GHOST` unlock gates.
- [Detection triggers, conversations, and creature audit](Research-DETECTION-TRIGGERS-AND-CREATURES) — every event, NPC conversation (`Abort >= 3`), non-hostile `Creature`, security camera, and exemption across `miss1`–`miss17`.
- [FM overrides, mod loading order, and uber_mod_path](Research-FM-OVERRIDES-AND-MOD-LOADING) — Dark Engine search order, `MountAllMods` / `modinfo.json` disassembly, `./res` and `cam_mod.ini` `uber_mod_path` overrides, switching FM translations in the Mods menu after a one-time config edit, and `$kexlang` behavior.

## Mods & configuration

- [Mods, KEX packaging, and config paths](Mods) — standalone `.kpf` mods (`detect_notify.kpf`, `commitment_issues.kpf`, `no_enemy_glow.kpf`), Squirrel `IDarkOverlayHandler` notes, Proton config paths, and mission skip bindings in `user.bnd`.

---

> [!NOTE]
> Findings and documentation in this wiki were compiled from direct binary,
> gamesys, and mission inspection with AI assistance.
