> [Home](Home) · [Configuration and Modding](Research#configuration-and-modding) · Squirrel Runtime & API

# Squirrel runtime, services, and overlay API

Consolidated reference for KEX Squirrel service bindings, method addresses, property/link/userdata quirks, `IDarkOverlayHandler` / `TOverlay` rendering, and `.kpf` script packaging rules in *Thief: The Dark Project Remastered*.

| At a Glance | Details |
|---|---|
| **Category** | [Configuration and Modding](Research#configuration-and-modding) |
| **Verified Against** | `Thief1Remastered.exe` (SHA-256 `6b15368b15c6a1309c4f10e050bd558e218072e7021e26f43415090ae036f31c`), `mods/thiefee.kpf`, `thief.kpf` (`dark.gam`) |
| **Key Targets** | `DarkUI` (`0x140f33aa0`), `DrkInv` (`0x140f339f0`), `IDarkOverlayHandler`, `Property.Set`, `sLink`, `cScrMsg` |

**Contents:** [Bound services & verified method addresses](#bound-services--verified-method-addresses) · [Properties, links, physics & userdata quirks](#properties-links-physics--userdata-quirks) · [Overlay handlers, DrawTOverlay & keyboard capture](#overlay-handlers-drawtoverlay--keyboard-capture) · [Script loading & packaging rules](#script-loading--packaging-rules) · [See also](#see-also)

---

## Bound services & verified method addresses

`Thief1Remastered.exe` registers **42 bound Squirrel services** around `.rdata` `0xf31000`–`0xf31400`, including `DrkInv`, `DarkUI`, `DrkPowerups`, `Locked`, `Container`, `PGroup`, and `Listener`.

- **Binding argument-count convention**: Native KEX Squirrel wrappers validate `stack_top == explicit_args + 1` (counting the implicit root/table argument), so a 0-arg method checks `cmp $0x1` and a 3-arg method checks `cmp $0x4`.

| Service / Table | Member / Method | Address / Details | Notes |
|---|---|---|---|
| `DarkUI` (`0x140f33aa0`) | `InvItem()` | `0x14030d060` | Returns integer object ID of currently selected item (`0` if none). Reads singleton `0x14f7202c8` (`[7]`). |
| `DarkUI` (`0x140f33aa0`) | `InvWeapon()` | `0x14030d100` | Returns integer object ID of currently selected weapon (`0` if none). Reads singleton `0x14f7202c8` (`[8]`). |
| `DarkUI` (`0x140f33aa0`) | `InvSelect(name)` | `0x14030d1a0` | Selects an inventory item by name/archetype. Note: inventory selection bindings are on `DarkUI` here, rather than `DrkInv`. |
| `DarkUI` | `IsCommandBound(cmd)` / `DescribeKeyBinding(cmd)` | — | Inspects `user.bnd` bindings filtered to the active input device (KBM vs. gamepad). |
| `DarkUI` | `TextMessage(msg, ms)` | — | Displays a timed HUD message (2-arg form used across `ae_*` mods). |
| `DrkInv` (`0x140f339f0`) | `CapabilityControl(...)` | `0x14030eb10` | Speed/capability control group handling. |
| `DrkInv` (`0x140f339f0`) | `AddSpeedControl(name, mult, time)` | `0x14030ece0` | Applies mid-mission movement speed multiplier (`ae_dt.kpf`). |
| `DrkInv` (`0x140f339f0`) | `RemoveSpeedControl(name)` | `0x14030eec0` | Removes a named speed multiplier. |
| `DrkPowerups` | `TriggerWorldFlash`, `ObjTryDeploy`, `CleanseBlood` | — | Powerup and blood-cleansing helpers bound in `0xf31000`–`0xf31400`. |
| `eEnvSoundLoc` | `kEnvSoundOnObj = 0`, `kEnvSoundAtObjLoc = 1`, `kEnvSoundAmbient = 2` | — | Environment sound location constants for `Sound.PlayEnvSchema`. |
| `Locked` / `Container` / `PGroup` / `Listener` | `Locked.IsLocked`, `Container.Add`, etc. | — | Bound core services for locks, containment, particle groups, and stim listeners. |

---

## Properties, links, physics & userdata quirks

| Area | Quirk / Constraint | Working Pattern |
|---|---|---|
| **Single-field `Property.Set`** | Calling `Property.Set` with 3 arguments raises an exception (often hidden inside `catch` blocks). | Pass 4 arguments with `""` as the field name: `Property.Set(player, "SlayResult", "", 3)`. |
| **Velocity properties** | `Physics.GetVelocity` and `Physics.SetVelocity` are missing from Squirrel's `Physics` table (`thiefee.kpf` uses `LaunchProjectile`, `SubscribeMsg`, `ValidPos`). | Use `Property.Get(obj, "PhysState", "Velocity")`, `Property.Set(obj, "PhysState", "Velocity", vec)`, and `Property.Get(obj, "PhysControl", "Velocity")`. |
| **Link inspection** | No global `LinkSource()` / `LinkDest()` helpers exist; `Link.GetAll(...)` returns a single-use iterator that throws `foreach used multiple times on a linkset instance` if iterated twice. | Wrap handles with `sLink(l)` for `.source`, `.dest`, `.flavor`; call `Link.GetAll(...)` fresh per loop or copy links into an array before calling `Link.Destroy(l)`. |
| **Simulation time** | `Engine.SimTime()` returns integer milliseconds; `GetTime()` is a `SqRootScript` method unavailable inside `IDarkOverlayHandler.DrawHUD()`. | Divide `Engine.SimTime()` deltas by `1000.0` for seconds; use `GetTime()` only inside `SqRootScript` methods. |
| **`cScrMsg` `userdata`** | Script messages such as `sFrobMsg` (`Frobber`, `Abort`, `SrcObjId`, `DstObjId`) are C++ `userdata` resolving fields through `_get`, not Squirrel tables. | `"Frobber" in message()` fails table-slot checks; wrap reads in `try { local f = message().Frobber; } catch (e) {}`. |
| **Contain events (`eContainEvent`)** | Constants match Thief II `gen.osm` (`0x1002e8e0`): `kContainQueryAdd = 0`, `kContainQueryCombine = 1`, `kContainAdd = 2`, `kContainRemove = 3`, `kContainCombine = 4`. | Pass `(obj, container, flags, combine)` or `(obj, container)` to `Container.Add` in Remastered. |
| **Inventory `Enter` debounce** | `OnFrobInvEnd()` can fire twice in one simulation tick when activated with `Enter`; `PlayEnvSchema(..., "Event Activate", ...)` can miss from inventory. | Debounce with `GetTime()`, check `message().Abort`, measure distance from `Player` instead of contained `self`, and use `Sound.PlaySchemaAtObject`. |
| **Finding AIs in `dark.gam`** | `Object.Named("AI")` returns `0`. | Scan entity IDs (`1..4096`) matching `Property.Possessed(id, "AI") || Property.Possessed(id, "AI_Team") || Object.InheritsFrom(id, Object.Named("Creature"))`. |
| **Lockpick archetypes** | `dark.gam` defines lockpick archetypes with mixed casing. | Check `LockPickSM` and `LockPickLG` (console commands `inv_select lockpicksm` / `lockpicklg` match case-insensitively). |
| **Top-level class order** | Squirrel evaluates `class Foo extends Bar` sequentially; forward references throw `the index '<Base>' does not exist` in `darkscript.log` and abort loading the rest of the `.nut` file. | Declare base classes (`T2StdTrap`, etc.) above all subclasses in the same `.nut` file (or in an earlier-loaded file), and check inheritance order in tests. |
| **`TrapMetaProp` `ScriptParams` casing** | Classic Thief II FMs use uppercase or mixed-case `ScriptParams` link data (`S1`, `R@1`). | Trim link strings and compare `s`/`a`/`r` prefixes and `@<tag>` keys case-insensitively with `.tolower()`. |
| **`thiefee.kpf` `decoration_handler` bug** | *(Verified in `mods/thiefee.kpf`, still present in Hotfix #1 `1.1.2` SHA-256 `20f6285c1ea8908faef3ff954a9f0c07af1445cf8daad6095cb059485fd405fd`)* `sq_scripts/libs/decoration_handler.nut` defines `OnDatabasePostLoad(message)` (`L106`), `OnDatabasePostSave(message)` (`L116`), and `OnDatabaseSave(message)` (`L126`), whereas `sq_scripts/libs/player.nut` invokes all three listeners with zero arguments (`L424`, `L457`, `L472`), throwing a parameter-count Squirrel error on save/load events. | Expect this error in `darkscript.log` when running Remastered scripts; decorations still initialize afterward. |
| **Runtime archetype `Scripts` mutation** | *(Reported by Harbringer2207 in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop))* Calling `Property.Set` on the `Scripts` property of multiple archetypes at runtime during mission startup triggered a heap corruption crash in the allocator (`0x14012cc87`). | Attach scripts statically via `.dml` patches or defer `Object.AddMetaProperty(...)` to `OnSim()`. |
| **`CreatureAttachment` (`sCreatureAttachInfo`)** | *(Verified in `Thief1Remastered.exe` at `0x140f21690` / `0x140f210d8`; initial discovery by Harbringer2207 in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop))* Passing a joint name string writes `0`; the relative transform (`rot[9]` at `+0x08`, `pos[3]` at `+0x2C`) is omitted from the property sdesc and cannot be set from Squirrel. | Pass integer `Joint` IDs (`0`–`21`, listed below) and integer `Rot Mode` (`0` Default, `1` Always Use Joint Rotation, `2` Never Use Joint Rotation). |
| **Player melee attack messages** | *(Reported by Harbringer2207 in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop))* `StartWindup`, `StartAttack`, and `EndAttack` (`sAttackMsg`) are sent directly to Squirrel scripts on `Player`. | Handle `OnStartWindup`, `OnStartAttack`, and `OnEndAttack` on `Player` without needing engine hooks. |
| **Live `ModelName` & `CretPose` limits** | *(Reported by Harbringer2207 in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop))* Updating `ModelName` on a live creature applies visually right away while `Property.Get` continues returning the old name briefly. `CretPose` has no effect on runtime-created creatures, `Puppet.PlayMotion` does nothing on AI-less creatures, and `MotActorTagList` does not take via `Property.SetSimple`. | Account for delayed `Property.Get` readback after live model swaps and configure `CretPose` / `MotActorTagList` in `.dml` archetypes instead. |
| **File I/O reads vs. write restriction** | *(Reported by Harbringer2207 in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods) & [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop))* Squirrel can read files via `file(path, "rb")` from both `kpf:/mods/<mod>/...` (finding its own archive prefix via `getstackinfos(2).src`) and `user:<filename>` (`Saved Games/Nightdive Studios/Thief Remastered/<filename>`), whereas writing to `user:` paths fails (`cannot open file`). | Read user overrides from `user:` JSON/config files at startup, and emit logs with `print()` or `DarkUI.TextMessage(...)`. |
| **Loadout shop & `constructor()` lifecycle** | *(Reported by Harbringer2207 in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods))* A `SqRootScript` on `Player` runs `constructor()` twice: after mission load before the shop opens (`StartingPoint` holds starting gear; `DrSMoneyStart` is unset) and again when gameplay starts (`DrSMoneyStart` / `DrSMoneySpent` are set). Shop rows group one per archetype and render weapons flat vs. items upright. | Add a `Purse` (`Loot.Gold`) to `StartingPoint` before the shop to grant starting gold, or add a `Tulz` object to display a custom Starting Gear line (removed at mission start). |
| **Inline `GameName` / `GameDesc` strings** | *(Reported by Harbringer2207 in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods))* Objects do not require a `.STR` entry for custom titles or descriptions. | Set `GameName` or `GameDesc` to `@<tag>: "<text>"` via `Property.SetSimple` (replace any internal `"` with `'`). |
| **Inventory removal physics quirk** | *(Reported by Harbringer2207 in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods))* Removing an object from inventory via script leaves it without active physics (floating in mid-air). | Spawn a fresh object when throwing or deploying items from script instead of ejecting inventory instances. |
| **`AI_Visibility` timer hold** | *(Reported by Harbringer2207 in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods))* The engine skips recalculating player visibility while `AI_Visibility` `"Last update time"` exceeds `Engine.SimTime()`. | Set `AI_Visibility` visibility fields to `0` and `"Last update time"` past `Engine.SimTime()` for invisibility; write `0` to resume normal calculation immediately. |
| **Awake/alive AI checks** | *(Reported by Harbringer2207 in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods) & [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop))* `AI_Mode` stays at `3` for ~`4` seconds after a scripted death before changing to `5`. | Check `AI_Mode != 5`, `HitPoints > 0`, and `!Object.HasMetaProperty(o, Object.Named("M-KnockedOut"))`. |
| **`SetTagBlock`, `SetEnvMapZone`, & `Teleport`** | *(Reported by Harbringer2207 in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods))* `Engine.SetTagBlock` / `GetTagBlock` / `SetEnvMapZone` work live (including Thief II New Sky blocks); `Object.Teleport` on `Player` restores horizontal heading cleanly while vertical pitch cannot be changed from script. | Restore player heading via `Object.Teleport` when needed; avoid relying on script-controlled pitch. |
| **`AI_BlkVis` concrete-only listener** | `AI_BlkVis` enters `g_AIBlockVisObjs` (`0x1419d13d0` in Steam `1.1.7352.0`) only for concrete objects (`o > 0`) via listener `0x14040ce60`, leaving archetype-level `AI_BlkVis` inactive. | Apply `AI_BlkVis` per concrete instance; remove only mod-owned entries in `OnDatabaseSave()` (preserving mission-authored entries) and restore synchronously in `OnSim()` (`message().starting`), `OnDatabasePostSave()`, and `OnDatabasePostLoad()` to avoid quickload visibility gaps. |
| **Detecting player crouch state** | No `GetPlayerMode()` getter exists in Squirrel (`PlayerMode`/`PlayerModeSimple` are Shock 2 setters). | Track `Camera.GetPosition().z - Object.Position(player).z` with hysteresis (head drops `-2.03` ft crouching, `-2.50` ft crouch steps, `-2.00` ft crouch-leaning) and freeze updates while `Camera.IsRemote()` is true. |

### `CreatureAttachment` (`sCreatureAttachInfo`) joint IDs (`0x140f21690`)

| ID | Joint Name | ID | Joint Name | ID | Joint Name |
|---:|---|---:|---|---:|---|
| `0` | N/A | `8` | Right Elbow | `16` | Right Knee |
| `1` | Head | `9` | Left Wrist | `17` | Left Ankle |
| `2` | Neck | `10` | Right Wrist | `18` | Right Ankle |
| `3` | Abdomen | `11` | Left Fingers | `19` | Left Toe |
| `4` | Butt | `12` | Right Fingers | `20` | Right Toe |
| `5` | Left Shoulder | `13` | Left Hip | `21` | Tail |
| `6` | Right Shoulder | `14` | Right Hip | | |
| `7` | Left Elbow | `15` | Left Knee | | |

---

## Overlay handlers, DrawTOverlay & keyboard capture

| Mechanism / API | Behavior & Constraints | Recommended Usage |
|---|---|---|
| **`IDarkOverlayHandler` lifecycle** | Removing an active handler while `DrawHUD()` is recursing over the handler list crashes the game; member fields directly on the native C++ subclass hit slot errors. | Call `DarkOverlay.RemoveHandler(...)` only at top-level script reload; store mutable state in a plain root-table dictionary (`g_ModState <- { ... }`) guarded by `if (!("g_..." in getroottable()))`. |
| **Reload & HUD sync** | Save reloads can repeat detection or state checks if timestamps jump backward/forward cleanly across loads. | Reset mission state in `DrawHUD()` when `Engine.SimTime()` jumps backward, leaps forward, or `Object.Named("Player")` changes; skip drawing when `Quest.Get("HideInterface") != 0`. |
| **`DrawTOverlay()` vs. `DrawHUD()`** | `DarkOverlay.DrawTOverlayItem(h)` only renders inside `DrawTOverlay()`, while `DrawBitmap`, `DrawSubBitmap`, `DrawString`, and `DrawLine` run inside `DrawHUD()` (including while the game is paused). `DrawLine` draws 1-pixel hairlines on integer canvas coordinates (no filled shape primitives). | Omit `DrawTOverlayItem(h)` on a frame to hide that item for that frame; stay under the **64-item** `CreateTOverlayItem` cap. For sharp 4K HUD icons, pair high-resolution PNGs with `.mtl` `"ui_scale <w> <h>"`. |
| **Bitmaps, sizing & config** | `DarkOverlay.GetBitmap(name, path)` defaults `path` to `"intrface\\"` and supports `.png`, `.dds`, `.tga`, `.pcx`, `.gif`, `.bmp`, and `.cel`. | Read `1:1` pixel canvas size via `Engine.GetCanvasSize(wRef, hRef)`, strings via `DarkOverlay.GetStringSize(text, wRef, hRef)`, and float/int config via `Engine.ConfigGetFloat` / `Engine.ConfigGetInt` using `float_ref()` / `int_ref()`. |
| **`HandleKey(ch, keycode)`** | Receives ASCII codes in `ch` and flags + scancode in `keycode` (`KB_FLAG_DOWN`). Printable keys collide with numeric scan codes (ASCII Space `32` collides with AT scan code `32` for `D`). | Match Space (`' '` / `32`) and letters on `ch`, restrict numeric scan-code checks to modifiers (Ctrl `29`/`157`, Shift `42`/`54`), and note raw gamepad buttons are skipped by `HandleKey`. |

---

## Script loading & packaging rules

- **Archive layout**: Package mod and FM `.kpf` archives in `mods/` or `fms/` using uncompressed `ZIP_STORED` with unique lowercase paths (`0` duplicates). As tested by **Harbringer2207** ([taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods)), KEX also reads `ZIP_DEFLATED` `.mis` entries (~`6:1` compression).
- **Auto-loaded Squirrel scripts**: Files placed at `sq_scripts/<name>.nut` load automatically when the `.kpf` is mounted, alongside `modinfo.json` (`title`, `author`, `version`, `description`).
- **Never ship `sq_scripts/init.nut` in mods or FMs**: Bundling `sq_scripts/init.nut` completely shadows `mods/thiefee.kpf/sq_scripts/init.nut`, disabling `NDPlayer`, `PlayerCore`, archetypes, UI overlays, and Remastered script fixes.
- **Avoid recursive `SetObjScripts` (`0x140966de0`) crashes**: Never call `Object.AddMetaProperty(...)` synchronously inside `OnBeginScript()`; defer initial metaprop attachment to `OnSim()` guarded by `message().starting` and a per-object `SetData` flag.

---

## See also

- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [Dormant multiplayer stack, New Sky, and engine bugs](Research-Dormant-Multiplayer-and-Engine-Bugs)
- [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay)
- [Mods, KEX packaging, and config paths](Mods)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
- [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks)
