# Involute Gear Generator

**File:** `Shape_Generation_Scripts/Involute_Gear_Generator_Mathamatical.py`  
**Version:** 1.6  
**Document Type:** Part

---

## Description

Generates a fully parametric involute spur gear directly in CATIA from user-defined parameters. The gear profile is calculated mathematically and built as a constrained sketch, then extruded. Optional shaft hole and keyway can be included. Settings are saved between sessions.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.10.0 |
| wxPython | Required |
| Open document | Part |
| Hybrid Design Mode | Should be **off** (script handles this automatically) |

---

## Usage

1. Open a CATPart document
2. Run the script
3. The parameter dialog appears — enter your gear parameters (see below)
4. Click **OK** — a progress bar shows while the geometry is being created
5. The gear is added as a new body in the part

---

## Parameters

| Parameter | Description | Typical Value |
|---|---|---|
| Module | Base unit of tooth size (Pitch Diameter / Teeth) | 2.0 mm |
| Number of Teeth | Total number of teeth | 24 |
| Pressure Angle | Angle of tooth profile | 20.0° |
| Clearance | Gap between tip and mating root | 0.25 mm |
| Steps | Resolution of the involute curve | 10 |
| Gear Thickness | Extrusion depth (face width) | 16.0 mm |
| Fillet Radius | Root fillet radius as a multiplier of module | 0.38 |
| Shaft Radius | Radius of centre bore hole | 5.0 mm |
| Key Width / Ratio | Keyway width (mm or ratio of shaft diameter) | 4.0 |
| Key Depth / Ratio | Keyway depth (mm or ratio of shaft diameter) | 4.0 |

---

## Dialog Buttons

| Button | Action |
|---|---|
| OK | Validates inputs and generates the gear |
| Cancel | Exits without generating |
| Reset Defaults | Restores factory default values (fields flash green) |
| Clear Saved | Deletes the saved user presets file |
| Help | Opens the full in-script user manual |

---

## Engineering Validation

The script checks your inputs against standard engineering limits before generating and warns you if:

- Pressure angle is below 14.5° (risk of undercutting)
- Number of teeth is below the theoretical minimum for the pressure angle
- Pressure angle is 45° or above
- Keyway depth cuts into the gear teeth
- Keyway depth is very shallow relative to its width
- Fillet radius exceeds the standard maximum
- Gear thickness is outside the standard range for the module
- Shaft diameter is outside the recommended range for the gear size
- Module is not a standard industrial value
- Teeth will be pointed at the tip

All warnings allow you to proceed anyway.

---

## Settings Persistence

Parameters are saved automatically to:
```
%APPDATA%\pycatia_scripts\Involute_Gear_Generator_Mathamatical\user_presets.json
```
The next time the script runs, your last-used values are pre-filled in the dialog.

---

## Notes

- The gear is placed on the XY plane centred on the origin
- The body is named with all key parameters for easy identification (e.g. `Involute Gear | M:2.0 | T:24 | PA:20.0°`)
- If an error occurs during generation the incomplete body is automatically deleted and a detailed error report is shown
- Hybrid Design Mode is temporarily disabled during generation if it is on, and restored afterwards
