# Measure Curve With 3 Points As Circle — Keep Construction

**File:** `Part_Document_Scripts/Measure_Curve_With_3_PTS_AS_CIRCLE_Keep_Con.py`  
**Version:** 1.2  
**Document Type:** Part (also works with Part inside Product or Process)

---

## Description

Identical to [[Measure Curve With 3 Points As Circle]] but keeps all construction geometry (extracted curve, datum points, fitted circle) in the part after measurement. Useful for inspecting or reusing the intermediate geometry.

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

1. Open a CATPart document containing a curve to measure
2. Run the script
3. Select the **curve** to measure — click OK when done
4. A message box displays the result
5. Construction geometry remains in a geometric set named `MEASURE CURVE AS CIRCLE`

---

## Output

A message box showing:
```
Radius: 25.43mm
Diameter: 50.86mm
```

If the curve is straight (points are collinear):
```
Radius: 0mm
Diameter: 0mm

Curve appears to be straight
Points are colinear
```

A geometric set named `MEASURE CURVE AS CIRCLE` is left in the part containing:
- `Curve_Extract_Datum` — the extracted datum curve
- `Point_Datum_1/2/3` — the three measurement points
- `Circle_To_Measure_Datum` — the fitted circle datum

---

## Notes

- The measurement is an approximation — accuracy depends on how circular the curve is
- Results are rounded to 2 decimal places
- To discard the construction geometry use [[Measure Curve With 3 Points As Circle]]
