# Create ISM OSM STEP Files

**File:** `Part_Document_Scripts/Create_ISM_OSM_STEP_Files.py`  
**Version:** 1.0  
**Document Type:** Part

---

## Description

Creates two separate STEP files — one for the ISM (Inside of Metal) surface and one for the OSM (Outside of Metal) surface. The user selects one face on each surface, and the script extracts the full connected surface by tangency propagation, then exports each as a STEP file named after the source part.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.8.3 |
| wxPython | Not required |
| Open document | Part containing ISM and OSM surfaces or solids |

---

## Usage

1. Open a CATPart document containing the ISM and OSM surfaces
2. Run the script
3. **Selection 1:** Click on any face on the **ISM** surface
4. **Selection 2:** Click on any face on the **OSM** surface
5. The script extracts both surfaces by tangency propagation, creates datums, and exports two STEP files

---

## Output

Files are saved in the same folder as the source CATPart:

| File | Contents |
|---|---|
| `PartName_ISM.stp` | ISM surface |
| `PartName_OSM.stp` | OSM surface |

> If files with the same name already exist they will be **overwritten**.

---

## Notes

- The script assumes the ISM and OSM surfaces are in **tangent continuity** — if not, the tangency extract may produce unexpected results
- A temporary geometric set `ISM_OSM_Surfaces` is created during processing and deleted when the script finishes
- Two temporary Part documents are created and closed automatically during export — CATIA display refresh is suppressed during this process
