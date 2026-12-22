> [Home](Home) · [Configuration and Modding](Research#configuration-and-modding) · Native 64-bit OSM ABI & Script Loading

# Native 64-bit OSM ABI & script loading

Reverse-engineering notes and live-verified probe results for native 64-bit Object Script Modules (`*-windows-x86_64.dll`) in *Thief: The Dark Project Remastered* (`Thief1Remastered.exe`).

| At a Glance | Details |
|---|---|
| **Category** | [Configuration and Modding](Research#configuration-and-modding) |
| **Verified Against** | `Thief1Remastered.exe`, `gen-windows-x86_64.dll`, `nvscript-windows-x86_64.dll`, `testosm-windows-x86_64.dll` |
| **Key Addresses** | `0x1409be4d0` (`cModuleEnumeratorImp::Open`), `0x1409bda20` (`LoadNativeModule`), `0x140969e20` (`IScriptMan::GetService`), `0x14048d550` / `0x14048eb80` (`darkdbmod`) |

**Contents:** [Exports, entry points & structs](#exports-entry-points--structs) · [COM interfaces & verified script service slots](#com-interfaces--verified-script-service-slots) · [`LoadNativeModule` & the `extracted_osm` bug](#loadnativemodule--the-extracted_osm-bug) · [`darkdbmod` `#script` quirk in `dbmods\*.dml`](#darkdbmod-script-quirk-in-dbmodsdml) · [`DarkActionWheel` vtable hooks (Wheel 2 items)](#darkactionwheel-vtable-hooks-wheel-2-items) · [Live verification & Proton behavior](#live-verification--proton-behavior) · [Steam vs. GOG binary parity & AOB scanning](#steam-vs-gog-binary-parity--aob-scanning) · [See also](#see-also)

---

## Exports, entry points & structs

Unlike 32-bit NewDark `.osm` modules (which export decorated `_ScriptModuleInit@20`), Remastered script modules are standard PE32+ DLLs named `<module>-windows-x86_64.dll` using the Win64 calling convention.

| Item | 32-bit NewDark (`.osm`) | 64-bit Remastered (`*-windows-x86_64.dll`) | Notes |
|---|---|---|---|
| **Module filename** | `<name>.osm` | `<name>-windows-x86_64.dll` | Suffix appended at `0x1409bf630` (`0x1409bf6cd`). |
| **Init export** | `_ScriptModuleInit@20` (`stdcall`) | `ScriptModuleInit` (Win64 C ABI) | Signature: `(const char* pszName, IScriptMan* pScriptMan, MPrintfFn pfnMPrintf, IMalloc* pMalloc, IScriptModule** ppModule) -> int`. |
| **Term export** | Optional `ScriptModuleTerm` | `ScriptModuleTerm` (Win64 C ABI) | Clean teardown hook called on module unload. |
| **DLL entry point** | `DllMain` | Non-zero `AddressOfEntryPoint` (`DllMain`) | Match shipped DLLs with an explicit `DllMain` rather than linking `/noentry`. |
| **`sScrClassDesc`** | 16 bytes | 32 bytes (`0x20`) | Four 8-byte pointers (`pszModule`, `pszClass`, `pszBaseClass`, `pfnFactory`); verified in `gen-windows-x86_64.dll` at `0x1800041bc`. |
| **`sMultiParm`** | 8 bytes (`4` + `4`) | 16 bytes (`0x10`) | 8-byte value/pointer union at `+0x0`, 4-byte `eMultiParmType` at `+0x8`, 4-byte pad at `+0xc` (`TrapRelay` `0x18000e755`). |

### `sScrMsg` Win64 field layout

| Offset | Type | Field | Notes |
|---|---|---|---|
| `+0x00` | `const void*` | `vtbl` | Persistent COM message vtable (`IUnknown` + persistent helpers). |
| `+0x08` | `uint32_t` | `ref_count` | 4-byte refcount + 4-byte alignment padding before next pointer. |
| `+0x10` | `const void*` | `persistent_vtbl` | Secondary persistence pointer (`8` bytes on Win64). |
| `+0x18` | `int32_t` | `from` | Source object ID. |
| `+0x1c` | `int32_t` | `to` | Destination object ID. |
| `+0x20` | `const char*` | `message` | Null-terminated ASCII message name. |
| `+0x28` | `int32_t` / `uint32_t` | `time` | Simulation timestamp in ms (`uint32_t`, LLP64 `unsigned long`). |
| `+0x2c` | `int32_t` | `flags` | Message flags. |
| `+0x30` | `sMultiParm` | `data` | 16 bytes (`+0x30..+0x3f`). |
| `+0x40` | `sMultiParm` | `data2` | 16 bytes (`+0x40..+0x4f`). |
| `+0x50` | `sMultiParm` | `data3` | 16 bytes (`+0x50..+0x5f`). |

- Methods returning aggregate `cMultiParm` / `cScrStr` values (such as `IPropertySrv::Get`) take a hidden out-pointer in `rdx` on Win64.

---

## COM interfaces & verified script service slots

`IScriptMan` is passed into `ScriptModuleInit` via wrapper vtable `0x140d8ff20`; `GetService` remains slot 12 (`+0x60`, forwarding via `0x140969e20`). Dark Engine service GUIDs (`0xd0`–`0x229`) match classic/NewDark 32-bit builds (`nvscript-windows-x86_64.dll` queries the same standard GUIDs).

| Interface / Service | GUID | Verified Slots / Offsets |
|---|---|---|
| **`IUnknown`** | `00000000-0000-0000-c000-000000000046` | `QueryInterface` (`+0x00`), `AddRef` (`+0x08`), `Release` (`+0x10`) |
| **`IScript`** | `d00000d0-7b50-129f-8348-00aa00a82b51` | 13 slots: `GetClassName` (`+0x18`), `ReceiveMessage` (`+0x20`), `ScalarDtor` (`+0x28`), `OnFinalRelease` (`+0x30`) |
| **`IScriptModule`** | `d40000d4-7b54-12a3-8348-00aa00a82b51` | 9 slots: `GetName` (`+0x18`), `GetFirstClass` (`+0x20`), `GetNextClass` (`+0x28`), `EndClassIter` (`+0x30`), `ScalarDtor` (`+0x38`), `OnFinalRelease` (`+0x40`) |
| **`IScriptMan`** | `cf0000cf-7b4f-129e-8348-00aa00a82b51` | `GetService` at slot 12 (`+0x60`) |
| **`IQuestScriptService` (`IQuestSrv`)** | `53000152-7bd2-1321-8348-00aa00a82b51` | `Init` (`+0x18`), `End` (`+0x20`), `SubscribeMsg` (`+0x28`), `UnsubscribeMsg` (`+0x30`), `Set` (`+0x38`), `Get` (`+0x40`), `Exists` (`+0x48`), `Delete` (`+0x50`) |
| **`IDarkUIScriptService` (`IDarkUISrv`)** | `9f00019f-7c1f-136e-8348-00aa00a82b51` | `Init` (`+0x18`), `End` (`+0x20`), `TextMessage` (`+0x28`), `ReadBook` (`+0x30`), `InvItem` (`+0x38`), `InvWeapon` (`+0x40`), `InvSelect` (`+0x48`) |
| **`IDebugScriptService`** | `d70000d7-7b57-12a6-8348-00aa00a82b51` | `Init` (`+0x18`), `End` (`+0x20`), `MPrint` (`+0x28`) |

- OSM `pfnMPrintf` routes to `mprintf.log`, whereas Squirrel `print()` routes to `darkscript.log` and `kexengine.log`.

---

## `LoadNativeModule` & the `extracted_osm` bug

`Thief1Remastered.exe` includes NewDark-style `.osi` manifest handling and `.kpf` DLL extraction code, but a scheme filter blocks loading DLLs from `user:/extracted_osm/`:

1. `cModuleEnumeratorImp::Open` (`0x1409be4d0`) checks `g_ScriptModulePath` (`script_module_path`, which defaults to `.` = game root) for `<name>.osi` (`0x1409be6fd`). If missing, `0x1409bf630` falls back to `bin:/<name>-windows-x86_64.dll`.
2. When an `.osi` manifest points into a `.kpf` archive, `0x1409beaf0` extracts the DLL into `user:/extracted_osm/<hash>_<name>.dll`.
3. `LoadNativeModule` (`0x1409bda20`, specifically `0x1409bdac0..0x1409bdb2a`) checks the resolved VFS prefix and only accepts `"base"` (`0x140c0a62c`) or `"bin"` (`0x140c8d810`). Any path beginning with `"user"` jumps straight to `return 0` (`0x1409bdca4`) without calling `LoadLibrary`.

- **Requirement for custom 64-bit script DLLs**: Install custom `<name>-windows-x86_64.dll` files directly in the game root directory (`bin:/<name>-windows-x86_64.dll`) rather than relying on `.kpf` `extracted_osm` extraction.

---

## `darkdbmod` `#script` quirk in `dbmods\*.dml`

During mission/gamesys loading, `darkdbmod` runs two passes: a `#script` dependency pass (`mode = 3`) before script initialization, and a patch application pass.

| DML Path | Handler Path | `#script` Without `FINGERPRINT` |
|---|---|---|
| Top-level `dark.gam.dml` / `miss_all.dml` / `miss*.mis.dml` | `0x14048e5e8` -> `0x14048c9c0` -> `0x140489f20` | Processed unconditionally (`mode = 3`). |
| Wildcard `dbmods\<target>\*.dml` | `0x14048eb80` -> `0x14048d550` (`0x14048f05e` forces `mode = 4`) | Discarded at `0x14048dcf8` unless `FINGERPRINT` or `!FINGERPRINT` matched (`[rsp+0x31] == 1`). |

- **Practical implication for converters and mods**: Always place `#script "<module>"` directives in top-level `<gamesys>.dml`, `miss_all.dml`, or `miss*.mis.dml` (or include a valid `FINGERPRINT` block inside `dbmods\*\*.dml`), or the engine will skip loading the script module before applying the patch.

---

## `DarkActionWheel` vtable hooks (Wheel 2 items)

Custom Wheel 2 (`WHEEL_ITEMS = 2`) entries added through a native OSM (such as `t2wheel-windows-x86_64.dll`) show stale stack counts or archetype-default 3D icons unless the module hooks two `DarkActionWheel` vtable slots to query and render the live inventory instance (`slot->objId`):

| Class / Struct | Offset / Slot | Member / Purpose |
|---|---|---|
| `DarkActionWheel` | `+0xb0` | `wheels` array data pointer |
| `DarkActionWheel` | `+0xbc` | `wheels` count |
| `DarkActionWheel` | `+0x238` | `active_wheel` (`WHEEL_ITEMS = 2`) |
| `DarkActionWheel` | `+0x240` / `+0x244` | Hovered slot indices (`hovered0`, `hovered1`) |
| `DarkActionWheel` vtable | Slot `9` (`+0x48`) | `GetItemCount(aw, wheel_idx, slot_idx) -> int32_t` |
| `DarkActionWheel` vtable | Slot `13` (`+0x68`) | `RenderSlot3DModel(aw, slot_idx, is_selected, KexStr* arch_name, x, y, alpha)` |
| `IContainSys` | Slot `23` (`+0xb8`) | `StackCountProp() -> IIntProperty*` |
| `IIntProperty` | Slot `20` (`+0xa0`) | `Get(prop, obj_id, int32_t* out_val) -> int32_t` |

- **Per-instance stack counts & 3D icons**: Inside `GetItemCount`, query `IContainSys::StackCountProp()` and read `IIntProperty::Get` for `slot->objId`. Inside `RenderSlot3DModel`, call the engine's inventory model setup and render helpers on `slot->objId` and destroy the incoming `KexStr*` `arch_name` before returning.
- **Freestanding Win64 C DLL notes**: Emit `int _fltused = 1;` whenever functions accept floating-point parameters, resolve `g_contain_sys_ptr` and helper addresses via AOB scanning (so hooks work across both Steam and GOG builds), and restore the original `DarkActionWheel` vtable pointer inside both `ScriptModuleTerm` and `DllMain` (`DLL_PROCESS_DETACH`).

---

## Live verification & Proton behavior

Verified in-game on Linux / Proton with a freestanding zero-import PE32+ probe (`testosm-windows-x86_64.dll`) paired with a mod `.kpf` (`miss_all.dml` + `sq_scripts/testosm_check.nut`):

- **No `WINEDLLOVERRIDES` needed**: Wine/Proton loaded `<game_dir>/testosm-windows-x86_64.dll` natively from the `bin:` path with zero overrides.
- **Confirmed call sequence**: `LoadLibrary` -> `DllMain` -> `ScriptModuleInit` -> `IScriptModule` class enumeration -> `TestOsmPing` factory -> `IScript::ReceiveMessage("BeginScript")` -> `IScriptMan::GetService` -> `IQuestSrv::Set("testosm_loaded", 1, 0)`.
- **Verified output**: `TestOsmCheck` (Squirrel script 1 on the same `TestOsmProbeMarker` object) logged `[TestOsmCheck] OnBeginScript testosm_loaded=1` and `[TestOsmCheck] Timer testosm_loaded=1` cleanly in `darkscript.log` and `kexengine.log` with zero crashes.
- **Windows Defender Smart App Control (`1.1.2` advisory)**: Nightdive noted alongside Hotfix #1 (`1.1.2`, Dec 11, 2026) that Windows Defender Smart App Control can block dynamic libraries (`*-windows-x86_64.dll`) from loading on Windows.

---

## Steam vs. GOG binary parity & AOB scanning

Both Steam and GOG `1.1.7352.0` builds share identical `ScriptModuleInit`, `squirrel.ini`, and `kernel32.dll` IAT imports, so freestanding native script DLLs load the same way across both stores. Because the GOG executable (`Galaxy64.dll`, `22,303,744` bytes) compiles out Steam Workshop, every internal engine RVA shifts compared to Steam (`steam_api64.dll`, `22,874,112` bytes):

| Symbol | Steam `1.1.7352.0` VA | GOG `1.1.7352.0` VA |
|---|---|---|
| `CreaturesUpdateAll` | `0x1400413E0` | `0x140041260` |
| `GetCreatureDesc` | `0x1400488B0` | `0x140048730` |
| `CreatureUpdateObjPos` | `0x140045160` | `0x140044FE0` |
| `wr_cell` | `0x14152B780` | `0x1414A2280` |
| `wr_num_cells` | `0x14156B740` | `0x1414E2240` |
| `g_pCreatureProp` | `0x1419D74C0` | `0x14194DF40` |

Native OSMs that hook engine internals should resolve targets with AOB scanning instead of hardcoded Steam RVAs or executable size/SHA-256 checks, and offline verification scripts should validate against both Steam and GOG builds when available.

---

## See also

- [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
- [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks)
