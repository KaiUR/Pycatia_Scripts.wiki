# Export Curve Lengths Surface Areas To CSV

**File:** `Part_Document_Scripts/Export_Curve_Lengths_Surface_Areas_To_CSV.py`  
**Version:** 1.0  
**Document Type:** Part (also works with Part inside Product or Process)

---

## Description

Iterates through all hybrid shapes in a selected geometric set (recursively through child sets) and uses the CATIA SPA workbench to measure each shape. Curves and lines report their length in mm. Surfaces report their area in mm². Points are listed with `N/A` for both measurements. Results are exported to a CSV file next to the CATPart.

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

1. Open a CATPart document containing a geometric set with curves or surfaces
2. Run the script
3. **Selection:** Select the **geometric set** to measure
4. The CSV is written automatically

---

## Output

A CSV file named `<PartName>_<SetName>_Measurements.csv` saved next to the CATPart, containing:

| Column | Description |
|---|---|
| Geometric Set | Full path of the containing geometric set |
| Name | Shape name |
| Type | Geometry type (Point, Curve, Line, Circle, Surface) |
| Length_mm | Length in mm (curves/lines/circles only) |
| Area_mm2 | Area in mm² (surfaces only) |

---

## Notes

- Child geometric sets are recursed automatically; the Geometric Set column shows the full path
- Shapes that cannot be measured (e.g. construction elements) are listed with a warning in the console
- For solid body mass properties use [[Export Mass CoG Inertia To CSV]]
