# Product Document Scripts

Scripts in this category require an open CATProduct document.

| Script | Description |
|---|---|
| [Batch Instance Name Equal Part Number](product-document/Batch-Instance-Name-Equal-Part-Number) | Sets every instance name in the assembly tree to match its part number |
| [Batch Rename Instances](product-document/Batch-Rename-Instances) | Batch renames all first-level instances in the active product with a configurable prefix, number, and suffix |
| [BOM Export To CSV](product-document/BOM-Export-To-CSV) | Exports a full bill of materials from the product tree to CSV |
| [BOM Export With Materials](product-document/BOM-Export-With-Materials) | Exports a bill of materials enriched with material name and mass to CSV |
| [Check Missing Files](product-document/Check-Missing-Files) | Checks all component file references in the assembly for missing or broken links |
| [Clash Detection Export](product-document/Clash-Detection-Export) | Runs interference/clash detection on the active assembly and exports results to CSV |
| [Export Assembly As STEP](product-document/Export-Assembly-As-STEP) | Exports the entire assembly as a single assembled STEP file |
| [Export Component Positions To CSV](product-document/Export-Component-Positions-To-CSV) | Exports the position matrix and translation of every component in the assembly to CSV |
| [Save Child Parts To STEP](product-document/Save-Child-Parts-To-STEP) | Saves all child CATParts in a product to individual STEP files |

---

**Requirements for all scripts in this category:**
- CATIA V5 running with an open CATProduct document
- Python >= 3.10
- pycatia >= 0.8.3
