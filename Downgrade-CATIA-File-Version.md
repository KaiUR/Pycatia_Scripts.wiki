# Downgrade CATIA File Version

Patches the embedded version tag inside `.CATPart`, `.CATProduct`, `.CATProcess`, and `.CATDrawing` files so they can be opened in an older CATIA V5 release.

A patched copy is saved alongside the original — the original file is never modified.

---

## How it works

CATIA V5 stores a `MinimalVersionToRead` tag in every file (e.g. `CATIAV5R30`). When opening a file, CATIA compares this tag to its own release and refuses if the file is newer. This script rewrites that tag — and the matching version strings throughout the file — to a lower release number.

**The file format is proprietary binary (`V5_CFV2` / `V5_CFV4`), not OLE.** No external libraries are required beyond wxPython.

> **Note:** Patching the version tag bypasses the version gate, but if the file uses geometry kernels, features, or data structures introduced in the original release, CATIA may still fail to load it after patching.

---

## Usage

1. Run the script — a file picker opens.
2. Select one or more CATIA files (`.CATPart`, `.CATProduct`, `.CATProcess`, `.CATDrawing`).
3. The dialog shows each file with its detected version (e.g. `R30 SP6 HF0`).
4. Set the **Target release** using the spinner (e.g. `29` for R29).
5. Click **Patch**.

Patched files are saved in the same folder as the originals with `_R{release}` appended to the filename:

```
Part1.CATPart  →  Part1_R29.CATPart
```

---

## Requirements

- Python >= 3.10
- wxPython
- CATIA does **not** need to be running

---

## What is patched

| Pattern | Example | Role |
|---------|---------|------|
| `V5RxxSPxHFx` | `V5R30SP6HF0` | Stream block version markers |
| `CATIAV5Rxx` | `CATIAV5R30` | `MinimalVersionToRead` value |
| `<Release>xx/<Release>` | `<Release>30/<Release>` | Save-version XML block |

The SP and HF numbers in the stream block markers are preserved unchanged — only the release number is rewritten. All replacements are same-length byte substitutions that cannot corrupt surrounding data.
