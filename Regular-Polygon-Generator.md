# Regular Polygon Generator

**File:** `Shape_Generation_Scripts/Regular_Polygon_Generator.py`  
**Version:** 1.0  
**Document Type:** Part

---

## Description

Creates a regular N-sided polygon in the active CATPart using GSD geometry. The user specifies the number of sides, a radius value (circumradius, inradius, or side length), an optional rotation offset, and an output plane. The Custom plane option prompts for a plane then a centre point selected directly from the CATIA model after clicking OK.

The script creates a geometric set containing:
- A **Vertices** sub-set with N vertex points
- N straight **edges** (hidden after creation)
- A **Polygon_Join** — a single closed wire joining all edges

Settings are saved between sessions.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.8.3 |
| wxPython | Required |
| Open document | Part |

---

## Usage

1. Open a CATPart document
2. Run the script
3. Set sides, radius, radius type, rotation, and plane in the dialog
4. Click **OK**
   - For axis-aligned planes (XY/XZ/YZ): a progress bar appears immediately and the polygon is created at the origin
   - For **Custom** plane: you will be prompted to select a plane then a centre point in CATIA before geometry is created
5. A new geometric set is added to the part

---

## Parameters

| Parameter | Description | Default |
|---|---|---|
| Sides | Number of sides. Minimum 3 (triangle). | `6` |
| Radius | Size value interpreted according to Radius Type. | `50.0` mm |
| Radius Type | How the radius value is interpreted (see below). | Circumradius (vertex) |
| Rotation | Rotation offset in degrees. 0° places the first vertex at the positive first-axis direction. | `0.0` |
| Plane | Output plane: XY, XZ, YZ, or Custom (select) | XY |

### Radius Types

| Type | Description | Conversion to circumradius |
|---|---|---|
| Circumradius (vertex) | Distance from centre to a vertex — the circumscribed circle radius | R_circ = input |
| Inradius (edge midpoint) | Distance from centre to the midpoint of an edge — the inscribed circle radius | R_circ = input / cos(π/N) |
| Side length | Length of one edge | R_circ = input / (2 × sin(π/N)) |

### Custom Plane Selection

When **Custom (select)** is chosen, after clicking OK you will be prompted in sequence:

1. **Select a plane** — any GSD plane or planar face in the active document
2. **Select a centre point** — any point-type element in the active document

The polygon is placed on the selected plane, with its centre at the projection of the selected point onto that plane.

---

## Dialog Buttons

| Button | Action |
|---|---|
| OK | Validates inputs and generates the polygon (with plane/point prompts if Custom) |
| Cancel | Exits without generating |
| Reset Defaults | Restores factory default values |
| Clear Saved | Deletes the saved user presets file |
| Help | Opens the full in-script user manual |

---

## Output

A geometric set named `Polygon_N{n}_R{r}mm` is created at the top level of the part tree containing:

```
Polygon_N6_R50mm
├── Vertices
│   ├── Vertex_01
│   ├── Vertex_02
│   │   ...
│   └── Vertex_06
├── Edge_01  (hidden)
├── Edge_02  (hidden)
│   ...
├── Edge_06  (hidden)
└── Polygon_Join  (closed wire)
```

The individual edges are hidden immediately after creation. `Polygon_Join` is the primary output — a single closed GSD wire ready for use as a pad or pocket profile.

---

## Settings Persistence

Settings are saved automatically to:
```
%APPDATA%\pycatia_scripts\Regular_Polygon_Generator\user_presets.json
```
The next time the script runs, your last-used values are pre-filled in the dialog.

---

## Notes

- The radius value in the geo set name always reflects the input value and type, not the internal circumradius
- For axis-aligned planes, the polygon is centred at the origin; for Custom plane, it is centred at the projected centre point
- Common polygons: 3 = triangle, 4 = square, 5 = pentagon, 6 = hexagon, 8 = octagon
