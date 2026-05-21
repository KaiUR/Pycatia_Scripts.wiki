# Export Geometric Set Structure To CSV

**File:** `Part_Document_Scripts/Export_Geometric_Set_Structure_To_CSV.py`  
**Version:** 1.0  
**Document Type:** Part

---

## Description

Exports the full geometric set tree from the active CATPart to a CSV file. For each geometric set and every element inside it, the script writes the name and depth in the tree. Useful for auditing complex parts and tracking geometry changes between versions.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.8.3 |
| wxPython | Not required |
| Open document | Part |

---

## Usage

1. Open a CATPart document
2. Run the script — no user input is required
3. The CSV file is created in the same folder as the part document

---

## Output

A CSV file named `PartName_Geometric_Set_Structure.csv` saved alongside the source CATPart:

```
Name,Depth,Notes
"[GEO SET] MySurfaces","0",""
"  Surface_Left","1",""
"  Surface_Right","1",""
"  [GEO SET] Reference","1",""
"    Curve_Top","2",""
```

- `[GEO SET]` prefix indicates a geometric set
- Indentation reflects depth in the tree
- The Depth column gives the numeric nesting level

---

## Notes

- The entire part tree is exported — there is no way to limit to a single geometric set
- If the output file is already open in another application the script will print a permission error and exit
