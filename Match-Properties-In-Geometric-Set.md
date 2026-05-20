# Match Properties In Geometric Set

**File:** `Part_Document_Scripts/Match_Properties_In_Geometric_Set.py`  
**Version:** 1.0  
**Document Type:** Part

---

## Description

Applies the visual properties of a single source element to every hybrid shape inside a selected geometric set. All shapes in the set (recursively including nested child sets) are updated in one batch operation. Names are not changed.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.8.3 |
| Open document | Part |

---

## Usage

1. Open a CATPart document containing a geometric set
2. Run the script
3. A CATIA selection prompt appears — select the **geometric set** to apply properties to
4. A second prompt appears — click the **source element** to copy properties from
5. All shapes in the set are updated to match the source's colour, line weight, line type, opacity and point symbol

---

## Properties Copied

| Property | Notes |
|---|---|
| Colour (RGB) | Applied via `SetRealColor` |
| Line weight | Index 1–63 |
| Line type | Index 1–63 |
| Opacity | 0 (transparent) to 255 (fully opaque) |
| Point symbol | Applied where supported; silently skipped otherwise |

---

## Notes

- The source element can be inside or outside the target geometric set
- All shapes are batched into a single selection and updated with one call per property — efficient on large sets
- Properties that are undefined on the source (status `catVisPropertyUnDefined`) are not copied
- Names are intentionally not changed — use [[Copy Name and Colour]] if you also need to copy the name
