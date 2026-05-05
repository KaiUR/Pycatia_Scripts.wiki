# Pycatia Scripts Wiki

Welcome to the documentation for the Pycatia Scripts collection. These scripts automate common tasks in CATIA V5 using the [pycatia](https://github.com/evereux/pycatia) Python library.

---

## Requirements

| Requirement | Version |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.8.3 (>= 0.9.5 for Process scripts) |
| wxPython | >= 4.2.5 (where required) |
| xlsxwriter | (Process export scripts only) |
| CATIA V5 | V5R32 |

---

## Installation

See the [[Installation and Setup]] page for full instructions on setting up Python, pycatia, and configuring CATIA V5 to run scripts.

---

## Script Categories

### [[Any Document Scripts]]
Scripts that work on Part, Product, or Process documents.

| Script | Description |
|---|---|
| [[Hide Planes And Axis Systems]] | Hides all planes and axis systems in the active document |
| [[Rename Hybrid Shapes]] | Renames multiple selected hybrid shapes in one go |
| [[Replace Name Hybrid Shapes]] | Find and replace text in the names of selected hybrid shapes |

---

### [[Part Document Scripts]]
Scripts that require an open CATPart document.

| Script | Description |
|---|---|
| [[Axis To Axis Keep Name]] | Moves hybrid shapes from one axis system to another, preserving names |
| [[Create ISM OSM STEP Files]] | Creates two STEP files from ISM and OSM surfaces |
| [[Export Points Axis and Geo Set To CSV]] | Exports points from a geometric set to CSV relative to a selected axis |
| [[Export Points Axis and Geo Set To XYZ]] | Exports points from a geometric set to XYZ relative to a selected axis |
| [[Export Points Geo Set To CSV]] | Exports points from a geometric set to CSV relative to the absolute axis |
| [[Export Points Geo Set To XYZ]] | Exports points from a geometric set to XYZ relative to the absolute axis |
| [[IGES Export Curve Axis]] | Exports curves as IGES after moving them to the absolute axis |
| [[Insert Points Catia]] | Imports points from a TXT or CSV file into CATIA |
| [[Insert Points Catia With Names]] | Imports named points from a TXT or CSV file into CATIA |
| [[Involute Gear Generator]] | Generates a fully parametric involute spur gear |
| [[Join Explicit No Connect]] | Joins surfaces or curves without checking for connexity |
| [[Join Explicit No Connect Curve]] | Joins curves without checking for connexity |
| [[Join Explicit No Connect Surface]] | Joins surfaces without checking for connexity |
| [[Measure Curve With 3 Points As Circle]] | Measures the radius of a curve by fitting a 3-point circle |
| [[Measure Curve With 3 Points As Circle Keep Con]] | Same as above but keeps the construction geometry |
| [[Measure Radius Surface]] | Measures the radius of a surface by intersection and 3-point circle |
| [[Measure Radius Surface Keep Con]] | Same as above but keeps the construction geometry |
| [[Translate Direction Distance Keep Name]] | Translates hybrid shapes by a direction and distance, preserving names |

---

### [[Process Document Scripts]]
Scripts that require an open CATProcess document.

| Script | Description |
|---|---|
| [[Export Process Table Parameters]] | Exports machining parameters from all operations to an Excel file |
| [[Export Resource List]] | Exports the names of all resources in a process document to CSV |

---

### [[Product Document Scripts]]
Scripts that require an open CATProduct document.

| Script | Description |
|---|---|
| [[Save Child Parts To STEP]] | Saves all child CATParts in a product to STEP files |

---

## Contributing

See [CONTRIBUTING.md](https://github.com/YOUR_USERNAME/Pycatia_Scripts/blob/main/CONTRIBUTING.md) for guidelines on submitting new scripts or reporting issues.
