# Mirror Keep Name And Structure

**File:** `Part_Document_Scripts/Mirror_Keep_Name_And_Structure.py`  
**Version:** 1.1  
**Document Type:** Part (also works with Part inside Product or Process)

---

## Description

Mirrors every hybrid shape inside a selected geometric set about a plane using a CATIA Symmetry operation, recreating the full geometric set structure in the current in-work object and preserving the original names of all shapes and geometric sets. Recurses through all child geometric sets automatically.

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

1. Open a CATPart document containing a geometric set and an axis system
2. Run the script
3. **Selection 1:** Select the **geometric set** to mirror
4. **Selection 2:** Select a **face of an axis system** to define the mirror plane
5. The mirrored structure is created inside the current in-work geometric set

---

## Output

A child geometric set named after the source is created inside the in-work object, containing the full recreated structure with all shapes mirrored and converted to datums:

```
[in-work object]
  └── SourceSetName
        ├── Shape_A
        ├── Shape_B
        └── ChildSetName
              ├── Shape_C
              └── Shape_D
```

---

## Notes

- The mirror plane must be defined by selecting a **face of an axis system** — selecting other geometry types will cause the script to exit with an error
- All results are datums — no parametric link to source geometry
- The source geometric set is not modified
- For mirroring individual selected shapes rather than a whole set use [[Mirror Keep Name]]
