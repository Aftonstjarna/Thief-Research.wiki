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

---

## Overlay handlers, DrawTOverlay & keyboard capture

| Mechanism / API | Behavior & Constraints | Recommended Usage |
|---|---|---|
| **`IDarkOverlayHandler` lifecycle** | Removing an active handler while `DrawHUD()` is recursing over the handler list crashes the game; member fields directly on the native C++ subclass hit slot errors. | Call `DarkOverlay.RemoveHandler(...)` only at top-level script reload; store mutable state in a plain root-table dictionary (`g_ModState <- { ... }`) guarded by `if (!("g_..." in getroottable()))`. |
| **Reload & HUD sync** | Save reloads can repeat detection or state checks if timestamps jump backward/forward cleanly across loads. | Reset mission state in `DrawHUD()` when `Engine.SimTime()` jumps backward, leaps forward, or `Object.Named("Player")` changes; skip drawing when `Quest.Get("HideInterface") != 0`. |
| **`DrawTOverlay()` vs. `DrawHUD()`** | `DarkOverlay.DrawTOverlayItem(h)` only renders inside `DrawTOverlay()`, while `DrawBitmap`, `DrawSubBitmap`, `DrawString`, and `DrawLine` run inside `DrawHUD()`. | Omit `DrawTOverlayItem(h)` on a frame to hide that item for that frame; stay under the **64-item** `CreateTOverlayItem` cap. |
| **Bitmaps, sizing & config** | `DarkOverlay.GetBitmap(name, path)` defaults `path` to `"intrface\\"` and supports `.png`, `.dds`, `.tga`, `.pcx`, `.gif`, `.bmp`, and `.cel`. | Read `1:1` pixel canvas size via `Engine.GetCanvasSize(wRef, hRef)`, strings via `DarkOverlay.GetStringSize(text, wRef, hRef)`, and float/int config via `Engine.ConfigGetFloat` / `Engine.ConfigGetInt` using `float_ref()` / `int_ref()`. |
| **`HandleKey(ch, keycode)`** | Receives ASCII codes in `ch` and flags + scancode in `keycode` (`KB_FLAG_DOWN`). Printable keys collide with numeric scan codes (ASCII Space `32` collides with AT scan code `32` for `D`). | Match Space (`' '` / `32`) and letters on `ch`, restrict numeric scan-code checks to modifiers (Ctrl `29`/`157`, Shift `42`/`54`), and note raw gamepad buttons are skipped by `HandleKey`. |

---

## Script loading & packaging rules

- **Archive layout**: Package mod and FM `.kpf` archives in `mods/` or `fms/` using uncompressed `ZIP_STORED` with unique lowercase paths (`0` duplicates).
- **Auto-loaded Squirrel scripts**: Files placed at `sq_scripts/<name>.nut` load automatically when the `.kpf` is mounted, alongside `modinfo.json` (`title`, `author`, `version`, `description`).
- **Never ship `sq_scripts/init.nut` in mods or FMs**: Bundling `sq_scripts/init.nut` completely shadows `mods/thiefee.kpf/sq_scripts/init.nut`, disabling `NDPlayer`, `PlayerCore`, archetypes, UI overlays, and Remastered script fixes.
- **Avoid recursive `SetObjScripts` (`0x140966de0`) crashes**: Never call `Object.AddMetaProperty(...)` synchronously inside `OnBeginScript()`; defer initial metaprop attachment to `OnSim()` guarded by `message().starting` and a per-object `SetData` flag.

---

## See also

- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay)
- [Mods, KEX packaging, and config paths](Mods)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
- [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks)
