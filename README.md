<p align="center">
  <img src=".github/art/icon.png" width="96" height="96" alt="chim icon" />
</p>

<h1 align="center">chim</h1>

<p align="center">
  Headless, byte-level editor and 43-tool MCP server for Skyrim Special Edition plugins (<code>.esp</code> / <code>.esm</code> / <code>.esl</code>), saves (<code>.ess</code>), and Morrowind / OpenMW modlists (<code>TES3</code> / <code>.bsa</code>).<br />
  Scriptable in Python 3.11+ with byte-identical round-trips and zero Creation Kit or xEdit GUI.
</p>

<p align="center">
  <a href="https://github.com/AlejandroAkbal/chim/blob/main/pyproject.toml">
    <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square" alt="Python 3.11+" />
  </a>
  <a href="https://modelcontextprotocol.io/">
    <img src="https://img.shields.io/badge/MCP-43%20Tools-B45309?style=flat-square" alt="43 FastMCP Tools" />
  </a>
  <a href="https://github.com/AlejandroAkbal/chim/blob/main/pyproject.toml">
    <img src="https://img.shields.io/badge/License-MIT-15803D?style=flat-square" alt="License: MIT" />
  </a>
  <a href="https://github.com/BadDogSkyrim/esplib">
    <img src="https://img.shields.io/badge/Engine-esplib%20%2B%20TES3%20%2B%20ESS-1F2937?style=flat-square" alt="Byte engines: esplib, TES3, ESS" />
  </a>
</p>

<p align="center">
  <img src=".github/art/preview.png" width="800" alt="chim 5-line Python plugin round-trip code alongside real FastMCP esp_get_record JSON output and 5-step safety transaction pipeline" />
</p>

<p align="center">
  <em>"The waking world is the amnesia of dream."</em> — Vivec, <em>The Thirty-Six Lessons of Vivec</em>, Sermon Eleven
</p>

## Five-line Python and real MCP output

Parse a Skyrim SE plugin and verify a byte-identical round-trip without launching a GUI:

```python
from chim.esp import ops

raw = open("tests/fixtures/sample.esp", "rb").read()
plugin = ops.load(raw)
assert ops.serialize(plugin) == raw  # True: byte-identical round-trip
```

Query the same fixture through the FastMCP server (`esp_get_record("tests/fixtures/sample.esp", "0x00000802")`):

```json
{
  "sig": "REFR",
  "form_id": 2050,
  "form_id_hex": "0x00000802",
  "flags": 1024,
  "flags_hex": "0x00000400",
  "data_size": 28,
  "is_compressed": false,
  "is_deleted": false,
  "is_persistent": true,
  "edid": null,
  "fields": [
    { "sig": "NAME", "size": 4, "value": "0x00000800" },
    { "sig": "DATA", "size": 24, "value": [100.0, 200.0, 300.0, 0.0, 0.0, 1.5707999467849731] }
  ]
}
```

## Quick start

`chim` uses [uv](https://docs.astral.sh/uv/). Because `esplib` is pinned directly from GitHub in `pyproject.toml`, `git` must be installed on the machine running `uv`.

```bash
git clone https://github.com/AlejandroAkbal/chim.git
cd chim
uv sync                 # core: mcp + esplib
uv sync --extra remote  # optional: paramiko for SSH RemoteHost and remote Papyrus compile
uv sync --extra dev     # optional: pytest
uv run chim-mcp         # start the stdio FastMCP server
```

Connect an MCP client (for example Claude Desktop, Cursor, or an agent harness) using stdio:

```json
{
  "mcpServers": {
    "chim": {
      "command": "uv",
      "args": ["--directory", "/path/to/chim", "run", "chim-mcp"],
      "env": {
        "CHIM_DATA_DIR": "/path/to/Skyrim Special Edition/Data"
      }
    }
  }
}
```

## Python usage examples

### Edit a Skyrim SE plugin

```python
from chim.esp import ops

plugin = ops.load(open("MyMod.esp", "rb").read())

for rec in ops.find_by_edid(plugin, r"^Rotfern"):
    print(rec.signature, hex(rec.form_id.value), rec.editor_id)

ops.set_flag(plugin, 0x00034200, ops.FLAG_INITIALLY_DISABLED, clear=True)
ops.move_ref(plugin, 0x00034200, pos=(1024.0, -512.0, 96.0), rot=(0.0, 0.0, 1.57))

open("MyMod.esp", "wb").write(ops.serialize(plugin))
```

### Inspect and clean a Skyrim SE `.ess` save

```python
from chim.save import analysis

raw = open("Save66.ess", "rb").read()
print(analysis.count_orphans(raw))
cleaned, report = analysis.clean(raw, mode="undefined")
open("Save66_clean.ess", "wb").write(cleaned)
```

### Transactional edit on a live Windows install over SSH

```python
from chim.esp import ops
from chim.esp.safety import DEFAULT_DATA_DIR, RemoteHost, transaction

with transaction(RemoteHost("user@host"), DEFAULT_DATA_DIR + r"\MyMod.esp") as txn:
    plugin = ops.load(txn.data)
    ops.set_flag(plugin, 0x00034200, ops.FLAG_INITIALLY_DISABLED, clear=True)
    txn.data = ops.serialize(plugin)
```

## MCP tool surface (43 tools)

All 43 tools are registered in [`chim/server.py`](chim/server.py) (see [`docs/TOOLS.md`](docs/TOOLS.md) for the Skyrim SE plugin and save parameter notes; the newer `TES3` and mod/BSA tools are documented inline in `chim/server.py`).

| Domain | Count | Tools |
| :--- | ---: | :--- |
| **Skyrim SE plugin read** | 4 | `esp_query`, `esp_get_record`, `esp_get_subrecords`, `esp_get_vmad` |
| **Skyrim SE record & cell edits** | 7 | `esp_set_flag`, `esp_move_ref`, `esp_clone_record`, `esp_clone_cluster`, `esp_insert_ref`, `esp_delete_records`, `esp_delete_cells` |
| **Skyrim SE subrecord, VMAD & masters** | 7 | `esp_set_subrecord`, `esp_patch_subrecord`, `esp_insert_subrecord`, `esp_delete_subrecord`, `esp_set_vmad`, `esp_add_master`, `esp_rename_master` |
| **Papyrus compilation** | 1 | `papyrus_compile` (Creation Kit `PapyrusCompiler.exe` locally on Windows or over SSH) |
| **Skyrim SE save (`.ess`) analysis & cleaning** | 4 | `save_info`, `save_count_orphans`, `save_list_undefined`, `save_clean_orphans` |
| **Morrowind / OpenMW `TES3` plugins** | 13 | `tes3_info`, `tes3_query`, `tes3_get_record`, `tes3_get_subrecords`, `tes3_set_subrecord`, `tes3_patch_subrecord`, `tes3_insert_subrecord`, `tes3_delete_subrecord`, `tes3_add_record`, `tes3_delete_records`, `tes3_mark_deleted`, `tes3_add_master`, `tes3_rename_master` |
| **Cross-engine mod, BSA & TES3MP pipeline** | 7 | `mod_install`, `mod_extract_bsa`, `mod_uninstall`, `mod_list`, `mod_export`, `mod_resolve`, `mod_verify` |

## Comparison with Elder Scrolls modding tools

| Tool | Interface | Skyrim SE `.esp`/`.esm`/`.esl` | `.ess` save cleaning | Morrowind `TES3` & `.bsa` | MCP / AI agent support |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **chim** | Python library + 43-tool MCP server | Yes (byte-identical via `esplib`) | Yes (Papyrus VM heap cleaner) | Yes (`TES3` CRUD, BSA extract, TES3MP roll/verify) | Native FastMCP |
| **xEdit (SSEEdit / TES3Edit)** | Windows GUI + Pascal scripts | Full record definitions | No | Separate build | None |
| **Creation Kit** | Windows GUI | Full authoring + Papyrus compiler | No | Separate (TES CS) | None |
| **FallrimTools (ReSaver)** | Java GUI | No | Full save & script cleaning | No | None |
| **Mutagen (.NET)** | C# library | Full typed Skyrim/Fallout API | No | No | None |

## Configuration

The MCP server resolves bare filenames and host targets through environment variables defined in [`chim/server.py`](chim/server.py). Absolute paths always pass through untouched.

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `CHIM_SSH_HOST` | unset (local host) | SSH `user@host` target for `RemoteHost` live edits and remote Papyrus compilation |
| `CHIM_DATA_DIR` | Steam SE `Data` on Windows/remote, else CWD | Directory for bare Skyrim SE plugin names |
| `CHIM_SAVE_DIR` | Per-user SE `Saves` on Windows/remote, else CWD | Directory for bare `.ess` save filenames |
| `CHIM_MW_DATA_DIR` | Steam Morrowind `Data Files` on Windows/remote, else CWD | Directory for bare Morrowind `TES3` plugin names |
| `CHIM_OPENMW_CFG` | `%USERPROFILE%\Documents\My Games\OpenMW\openmw.cfg` on Windows/remote, else `./openmw.cfg` | Path to `openmw.cfg` for OpenMW/TES3MP load-order and asset resolution |
| `CHIM_PLUGINS_TXT` | `%LOCALAPPDATA%\Skyrim Special Edition\plugins.txt` on Windows/remote, else `./plugins.txt` | Path to Skyrim `plugins.txt` for load-order operations |
| `CHIM_MOD_MANIFESTS` | `chim_mods` sibling directory next to `openmw.cfg` | Directory storing `chim` mod install manifests |
| `CHIM_DOWNLOADS` | `%USERPROFILE%\Downloads` on Windows/remote, else CWD | Default archive directory for `mod_install` |

## Safety model

Every mutating plugin tool runs inside `chim.esp.safety.transaction`:

1. **Lock check:** Refuses before touching disk if Skyrim, the launcher, Creation Kit, CKPE, or OpenMW / `openmw-cs` is running (uses native process checks on Windows/SSH and `pgrep` on macOS/Linux).
2. **Timestamped backup:** Copies the target file to `<name>.<YYYYmmdd-HHMMSS>.bak`.
3. **Atomic mutation:** Parses bytes, applies edits, recomputes GRUP sizes and `HEDR.num_records`, handles record decompression and `XXXX` oversized fields, and serializes.
4. **Independent verification and rollback:** Re-reads the written file and validates it walk-clean with chim's independent fallback parser (`chim/esp/records.py`). Any verification failure restores the backup and raises.

For `.ess` saves, `save_clean_orphans` defaults to `dry_run=True`, refuses while the game is running, never overwrites the input save (writes `<name>_CHIMCLEAN.ess` and copies the paired `.skse` cosave), and re-parses the output to confirm orphan removal.

## Repository layout and tests

```text
chim/
├── chim/
│   ├── server.py         # 43-tool FastMCP server
│   ├── esp/              # Skyrim SE engine: ops.py (esplib adapter), safety.py, papyrus.py, legacy parser
│   ├── save/             # .ess container parser, Papyrus VM heap, orphan cleaner
│   ├── tes3/             # Morrowind TES3 container/ops, BSA extractor, analysis
│   ├── loadorder.py      # Load-order management
│   ├── modinstall.py     # Archive installer (.7z/.zip/.rar) and manifest tracker
│   ├── modlock.py        # Frozen TES3MP bundle rolling and SHA verification
│   └── assets.py         # Used-asset closure resolver
├── docs/
│   ├── SPEC.md           # On-disk plugin format and interface contract
│   ├── TOOLS.md          # Skyrim SE MCP tool reference
│   └── published.md      # Write-up: "The Tower Within the Tower"
└── tests/                # pytest suite + synthetic sample.esp fixture
```

Run the test suite locally:

```bash
uv run --extra dev pytest -q
```

## Known limits

- **Skyrim SE and Morrowind only:** Oblivion, Fallout 3/NV/4, and Starfield plugin formats are not supported.
- **No master insertion mid-list:** `esp_add_master` and `tes3_add_master` append only (and rename in place) because inserting a master mid-list shifts upper FormID bytes across the plugin.
- **Save cleaning caution:** Like ReSaver, removing orphaned Papyrus script instances from `.ess` files is recovery tooling and can still break mods with cross-script state; always keep the original save file.
- **Papyrus compilation requires Creation Kit:** `papyrus_compile` invokes Bethesda's `PapyrusCompiler.exe` on Windows (locally or over SSH via `CHIM_SSH_HOST`) and does not ship a compiler binary.
- **Pinned git dependency:** `esplib` is installed from GitHub via `[tool.uv.sources]` in `pyproject.toml`, requiring `git` during `uv sync`.

## License

MIT (see [`pyproject.toml`](pyproject.toml)).
