# Batch Isolate Geometric Set

**File:** `Part_Document_Scripts/Batch_Isolate_Geometric_Set.py`  
**Version:** 1.2  
**Document Type:** Part (also works with Part inside Product or Process)

---

## Description

Isolates every hybrid shape inside a selected geometric set in one operation. Each element is replaced with a datum of the same type, preserving the original name. Supports points, curves, lines, circles, and surfaces.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.8.3 |
| wxPython | Not required |
| Open document | Part, or Part inside Product/Process |

---

## Usage

1. Open a CATPart document containing a geometric set with hybrid shapes
2. Run the script
3. Select the **geometric set** to isolate — click OK when done
4. Every element in the set is replaced with a datum, preserving names

---

## Notes

- Only the top-level elements of the selected geometric set are isolated — child geometric sets are not recursed into
- Any parametric links to the isolated shapes from elsewhere in the part will break
- Geometry types not supported (e.g. sketches) are skipped with a warning printed to the console
- The same reliable datum pattern used by [[Axis To Axis Keep Name]] and [[Translate Direction Distance Keep Name]]
