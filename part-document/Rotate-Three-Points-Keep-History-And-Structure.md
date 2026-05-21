# Rotate Three Points Keep History And Structure

**File:** `Part_Document_Scripts/Rotate_Three_Points_Keep_History_And_Structure.py`  
**Version:** 1.0  
**Document Type:** Part (also works with Part inside Product or Process)

---

## Description

Rotates every hybrid shape inside a selected geometric set using a three-point rotation definition (start point, centre point, end point), recreating the full geometric set structure in the current in-work object and preserving the original names of all shapes and geometric sets. Recurses through all child geometric sets automatically. Results are left as live parametric features with a link to the source geometry.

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

1. Open a CATPart document containing a geometric set and three points
2. Run the script
3. **Selection 1:** Select the **geometric set** to rotate
4. **Selection 2:** Select the **start point**
5. **Selection 3:** Select the **centre point** (defines the rotation axis and pivot)
6. **Selection 4:** Select the **end point**
7. The rotated structure is created inside the current in-work geometric set

---

## Output

A child geometric set named after the source is created inside the in-work object, containing the full recreated structure with all shapes rotated as live parametric features:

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

- All results are live parametric features — they retain a link to the source geometry and can be edited
- The source geometric set is not modified
- The selected geometric set must not be the current in-work object — the script will exit with an error if this is the case
- Use this script when you need to keep the parametric history; use [[Rotate Three Points Keep Name And Structure]] when you want isolated datums instead
- For rotating individual selected shapes rather than a whole set use [[Rotate Three Points Keep History]]
- For rotation defined by an explicit angle use [[Rotate Angle Keep History And Structure]]
