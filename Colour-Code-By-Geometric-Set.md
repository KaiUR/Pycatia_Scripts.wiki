# Colour Code By Geometric Set

**File:** `Part_Document_Scripts/Colour_Code_By_Geometric_Set.py`  
**Version:** 1.0  
**Document Type:** Part

---

## Description

Assigns a unique colour to every hybrid shape inside each direct child geometric set of a selected parent set. Colours are generated from an evenly-spaced HSV palette (80% saturation, 90% brightness) so the results are visually distinct regardless of how many child sets there are. All shapes within each child set are updated directly — including shapes inside nested child sets.

Shapes sitting directly in the parent set (not inside any child) are left unchanged.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.8.3 |
| Open document | Part |

---

## Usage

1. Open a CATPart document with a geometric set that contains child geometric sets
2. Run the script
3. A CATIA selection prompt appears — select the **parent** geometric set
4. Each child set is assigned a palette colour; all shapes inside it are updated
5. The console prints each child set name and its assigned RGB value

---

## Notes

- Requires at least one child geometric set inside the selected parent — shapes directly in the parent are skipped
- Colours are set directly on individual shapes (`inheritance=0`), so they are visible to other scripts such as [[List Properties To CSV]] and [[Select By Colour]]
- Running the script again generates a fresh palette, overwriting previous colours
