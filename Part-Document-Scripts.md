# Part Document Scripts

Scripts in this category require an open CATPart document. They will not work on Product or Process documents unless stated otherwise.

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

**Requirements for all scripts in this category:**
- CATIA V5 running with an open CATPart document
- Python >= 3.10
- pycatia >= 0.8.3

> Some scripts also work when a Part is open inside a Product or Process — see individual script pages for details.
