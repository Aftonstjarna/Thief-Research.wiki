> [Home](Home) · [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) · Subtitles & Localization

# Subtitles, `.SUB` lookup tables, and `base.kpf` localization

Reference for how *Thief: The Dark Project Remastered* (`Thief1Remastered.exe`) separates in-game subtitle mappings (`.SUB` files) from localized text (`base.kpf/localization/loc_*.txt`) and stores cutscene subtitles as loose `.srt` files in `movies/`.

| At a Glance | Details |
|---|---|
| **Category** | [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) |
| **Verified Against** | `Thief1Remastered.exe`, `base.kpf`, `thiefee.kpf`, `fms/thief-ttm.kpf`, `movies/*.srt` |
| **Key Files** | `subtitles/*.SUB`, `localization/loc_<lang>.txt`, `movies/*.srt` |

**Contents:** [Architecture overview](#architecture-overview) · [In-game `.SUB` files (`subtitles/*.SUB`)](#in-game-sub-files-subtitlessub) · [Localization tables (`base.kpf/localization/loc_*.txt`)](#localization-tables-basekpflocalizationloc_txt) · [Engine token resolution and literal text fallback (`Thief1Remastered.exe`)](#engine-token-resolution-and-literal-text-fallback-thief1remasteredexe) · [Cutscene & briefing subtitles (`movies/*.srt`)](#cutscene--briefing-subtitles-moviessrt) · [Subtitle config variables](#subtitle-config-variables) · [Extraction notes and known quirks](#extraction-notes-and-known-quirks) · [See also](#see-also)

---

## Architecture overview

| Component | Location | Role |
|---|---|---|
| In-game voice-to-key tables | `thiefee.kpf` (`subtitles/TG_*.SUB`, 29 files) and `fms/thief-ttm.kpf` (`subtitles/TTM_*.SUB`, 15 files) | Maps audio clip IDs and speaker labels to `$`-prefixed localization keys |
| Localized strings | `base.kpf` (`localization/loc_<lang>.txt`, 9 languages) | Stores speaker names, formatting templates, and translated subtitle lines |
| Voice audio files | `thief.kpf` (`snd/<voice>/<lang>/<clip>.wav`) | WAV filenames match the `sub <ID>` entries inside `.SUB` files |
| Cutscene & briefing subtitles | `<game_dir>/movies/*.srt` (187 files across 9 languages; 19 base English files) | Standard `.srt` files loaded alongside `.webm` videos |

---

## In-game `.SUB` files (`subtitles/*.SUB`)

- **`thiefee.kpf`** contains **29** files in `subtitles/` (`TG_APE1.SUB` through `TG_THIEF2.SUB`), covering **2,708** line references across **22** speaker names (`TYPE` values: `BARK`, `CONVO`, `PLAYER`, `URGENT`).
- **`fms/thief-ttm.kpf`** (*The Tarnished Mirror*) contains **15** files in `subtitles/` (`TTM_*.SUB`), covering **1,635** line references across **12** speaker names (`TYPE` values: `BARK`, `CONVO`, `PLAYER`).

Each file uses NewDark's `SUB1` block format, where `sub <ID>` matches the audio clip filename in `thief.kpf` (for example, `AB1A1__1` maps to `snd/ape1/English/ab1a1__1.wav`), and `DESCR` / `text` point to `$`-prefixed localization keys:

```text
SUB1
{
	TYPE "BARK"
	DESCR "$name_APE_BEAST"
	sub AB1A1__1 { text "$AB1A1__1" }
	sub AB1A1__4 { text "$AB1A1__4" }
```

### Loader behavior (`source\cam\framewrk\subtitles.cpp`)

At `0x1404b8b70`–`0x1404b8cc0`, the subtitle loader enumerates `subtitles/` for `*.sub` across the Dark Engine search path (`uber_mod_path` → `mod_hd` → active FM → `mod_path` → `resname_base`) and checks for the `.sub` extension without regard to case (`0x1404b8c59`–`0x1404b8c77`).

---

## Localization tables (`base.kpf/localization/loc_*.txt`)

`base.kpf` stores **9** language files inside `localization/`:

- `loc_english.txt`
- `loc_french.txt`
- `loc_german.txt`
- `loc_italian.txt`
- `loc_spanish.txt`
- `loc_portuguese.txt`
- `loc_japanese.txt`
- `loc_chinese_hans.txt`
- `loc_chinese_hant.txt`

In `localization/loc_english.txt` (`7,413` lines total), in-game subtitle strings are grouped into three sections covering both *Thief Gold* and *The Tarnished Mirror*:

- **`[subtitles/util]`** (lines `3046`–`3049`, `2` keys): display format templates (`$name = "{}: "`, `$message = "{}"`).
- **`[subtitles/names]`** (lines `3050`–`3081`, `30` keys): speaker display labels (for example, `$name_APE_BEAST = "APE BEAST"`).
- **`[subtitles]`** (lines `3082`–`7341`, `4,253` keys): subtitle text keyed by audio clip ID (for example, `$AB1A1__1 = "Whatsie that?"`).

---

## Engine token resolution and literal text fallback (`Thief1Remastered.exe`)

Disassembly of the KEX localization lookup helpers shows how `Thief1Remastered.exe` resolves strings parsed from `.SUB` files:

- **Subtitle line lookup (`0x140380710`)**: Checks `rdx[0] == '$'` (`0x24` at `0x140380726`). If the string starts with `$`, it queries section `"subtitles"` (`0x140c8fda8`, length `9`) through the KEX localization manager (`0x1403801f0` → `0x14002a730` → `0x14002a890`). If the string does not start with `$`, or if the key is missing from `"subtitles"`, it returns the input pointer unchanged (`0x14038079e`).
- **Speaker `DESCR` lookup (`0x1403807b0`)**: Runs the same `$` check (`0x1403807c6`) against section `"subtitles/names"` (`0x140c8fdb8`, length `15`), returning the raw input string if unprefixed or missing (`0x14038083e`).
- **Format template lookup (`0x140380850`)**: Reads `$name` and `$message` from section `"subtitles/util"` (`0x140c8fde0`).

Because unprefixed strings bypass the lookup and missing `$` keys fall back to the raw string:

- Classic NewDark `.SUB` files that embed literal English text directly (without a leading `$`) work in `subtitles/` without modifying `base.kpf/localization/`.
- Any `$` token that is misspelled or missing from `loc_<lang>.txt` renders on screen verbatim as `$KEY`.

---

## Cutscene & briefing subtitles (`movies/*.srt`)

Movie subtitles are stored loose on disk in `<game_dir>/movies/` rather than inside a `.kpf` archive:

- **`187` `.srt` files total**, consisting of **`19` base English files** (`b01.srt`–`b17.srt`, `cs06.srt`, `cs11.srt`, `cs14.srt`) alongside localized variants (`_de.srt`, `_es.srt`, `_fr.srt`, `_it.srt`, `_ja.srt`, `_pt.srt`, `_zh-Hans.srt`, `_zh-Hant.srt`).
- Loaded by `kexEngine\source\enginelib\movie\srt.cpp` (`0x14008dedf` appends `.srt`).

---

## Subtitle config variables

Default settings in `base.kpf` (`defaults/cam_ext.cfg`):

```ini
; Subtitles
;enable_subtitles
subtitles_show_descr
subtitles_show_volume
subtitles_max_dist_bark 50
```

Subtitle variables referenced in `Thief1Remastered.exe`:

- `subtitles_font_name`, `subtitles_font_dir`, `vector_subtitles`
- `subtitles_show_descr`, `subtitles_show_volume`, `subtitles_vol_dist_limits`
- `subtitles_max_count`, `subtitles_extra_time`, `subtitles_max_dist`, `subtitles_max_dist_<type>`
- `subtitles_color_<type>`, `subtitles_dim`, `subtitles_spacing`, `subtitles_hide_types`
- `subtitles_bg_color`, `subtitles_bg_textwidth`, `movsubtitles_bg_color`, `movsubtitles_bg_textwidth`

---

## Extraction notes and known quirks

- **`680` unreferenced keys in `[subtitles]`**: `loc_english.txt` defines `680` keys that are not referenced by any `.SUB` file in `thiefee.kpf` or `fms/thief-ttm.kpf`. Most are non-verbal sounds such as `(Sniffing)`, `(Coughing)`, `(Humming)`, and combat grunts (`Aaaargh!`), along with a few unused Hermit lines (`$HMTA12101`–`$HMTA12104`).
- **Typo mismatch in `TG_HERMIT.SUB`**: `subtitles/TG_HERMIT.SUB` contains `sub HMTA0SI1 { text "$HMTA0SI1" }` (matching `snd/Hermit/English/HMTA0SI1.WAV` in `thief.kpf`), whereas `loc_english.txt` defines the key as `$HMTA0SL1` (`L` instead of `I`), causing `0x140380710` to fall back to `"$HMTA0SI1"`.
- **Thief II FM audio overrides vs. base `SUBTITLES.SUB`**: Because `subtitles.cpp` indexes `Sub` and `MultiSub` blocks by audio clip stem across all mounted `subtitles/*.sub` files, bundling T2Fix's `SUBTITLES.SUB` inside a Thief II FM `.kpf` causes vanilla Thief II campaign subtitles to appear over custom FM audio whenever the FM replaces a stock `.wav` stem. Prune overridden stems from non-FM base `.sub` files and omit Thief II campaign `MOVIES.SUB` and `MOVIE_*.SRT` when packaging FMs.
- **Adding new KEX UI languages (`langhook` `D3DCOMPILER_47.dll` proxy)**: Normal `mods/*.kpf` archives cannot add new entries to *Options → Game → Language* because KEX reads `localization/loc_*.txt` and fonts only from core startup archives (`base.kpf`, `thief.kpf`, `thiefee.kpf`, `t1vault.kpf`). Community MIT proxy `langhook` (`raven4444/thief-tdp-remastered-pl`) mounts extra `.kpf` archives right after `t1vault.kpf` via KEX's archive manager vtable so custom `loc_*.txt` files (`[!meta]` + UTF-8) and fonts register as built-in languages without editing vanilla archives (requires `WINEDLLOVERRIDES="d3dcompiler_47=n,b" %command%` on Proton).

### Quick Python extraction example

Reads `subtitles/*.SUB` from `thiefee.kpf` (or `fms/thief-ttm.kpf`) and resolves `$name_*` and `$<ID>` tokens against `base.kpf/localization/loc_english.txt`:

```python
import re, zipfile

def load_loc_sections(base_kpf="base.kpf", loc_file="localization/loc_english.txt"):
    sections, cur = {}, None
    with zipfile.ZipFile(base_kpf) as z:
        for line in z.read(loc_file).decode("utf-8", errors="replace").splitlines():
            s = line.strip()
            if s.startswith("[") and s.endswith("]"):
                cur = s[1:-1]
                sections.setdefault(cur, {})
            elif cur and s.startswith("$") and "=" in s:
                k, v = s.split("=", 1)
                sections[cur][k.strip()] = v.strip().strip('"')
    return sections

loc = load_loc_sections()
names = loc.get("subtitles/names", {})
lines = loc.get("subtitles", {})

with zipfile.ZipFile("thiefee.kpf") as z:
    for fn in sorted(n for n in z.namelist() if n.lower().endswith(".sub")):
        text = z.read(fn).decode("utf-8", errors="replace")
        text = re.sub(r'DESCR\s+"(\$[^"]+)"', lambda m: f'DESCR "{names.get(m.group(1), m.group(1))}"', text)
        text = re.sub(r'text\s+"(\$[^"]+)"', lambda m: f'text "{lines.get(m.group(1), m.group(1))}"', text)
        print(f"=== {fn} ===\n{text[:300]}\n")
```

---

## See also

- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading)
- [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-Non-Vanilla-Settings-and-Movement-Binds)
- [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks)
