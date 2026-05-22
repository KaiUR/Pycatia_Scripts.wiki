# Shape Generation Scripts

Scripts in this category generate geometry programmatically from user-defined parameters. They require an open CATPart document unless stated otherwise.

| Script | Description |
|---|---|
| [[Custom Coordinate Airfoil Generator]] | Generates a GSD point set and spline from user-supplied X Y (or X Y Z) coordinates loaded from a file or pasted into the dialog |
| [[Involute Gear Generator]] | Generates a fully parametric involute spur gear |
| [[NACA 4 Digit Airfoil Generator]] | Generates a NACA 4-digit series airfoil as a GSD point set and closed spline at a user-defined chord length and resolution |
| [[Spring Generator]] | Generates a parametric helical spring solid from wire diameter, coil diameter, free length, and coil count |

---

**Requirements for all scripts in this category:**
- CATIA V5 running with an open CATPart document
- Python >= 3.10
- pycatia >= 0.8.3

> See individual script pages for any additional package requirements.
