# Check Duplicate Names In Geometric Set

**File:** `Part_Document_Scripts/Check_Duplicate_Names_In_Geometric_Set.py`  
**Version:** 1.1  
**Document Type:** Part (also works with Part inside Product or Process)

---

## Description

Scans a selected geometric set and all its child sets recursively, reporting any elements that share the same name. Results are shown in a scrollable dialog. Duplicate names are a common source of macro errors and unexpected behaviour when searching or referencing geometry by name.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.8.3 |
| wxPython | Required |
| Open document | Part, or Part inside Product/Process |

---

## Usage

1. Open a CATPart document containing a geometric set
2. Run the script
3. Select the **geometric set** to scan — click OK when done
4. A dialog shows the results

---

## Output

**No duplicates found:**
A message dialog confirms the set is clean and shows how many elements were scanned.

**Duplicates found:**
A scrollable dialog lists each duplicate name, how many times it appears, and which geometric set each occurrence is in:

```
Found 2 duplicate name(s) in 'MySurfaces'.
45 element(s) scanned.

------------------------------------------------------------

'Surface_Left' appears 2 time(s):
    in: 'MySurfaces'
    in: 'MySurfaces_Old'

'Curve_Top' appears 3 time(s):
    in: 'MySurfaces'
    in: 'Ref_Curves'
    in: 'Ref_Curves'
```

---

## Notes

- The scan is recursive — all child geometric sets inside the selected set are also scanned
- Duplicate detection uses exact name matching
