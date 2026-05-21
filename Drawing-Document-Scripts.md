# Drawing Document Scripts

Scripts in this category work on CATDrawing documents. Batch export scripts do not require an open drawing — they process files in a selected folder.

| Script | Description |
|---|---|
| [[drawing-document/Batch CATDrawing To DXF]] | Exports all CATDrawing files in a selected folder to DXF |
| [[drawing-document/Batch CATDrawing To PDF]] | Exports all CATDrawing files in a selected folder to PDF |
| [[drawing-document/Export Drawing Dimensions To CSV]] | Exports all dimensions from the active CATDrawing to CSV |
| [[drawing-document/Update Title Block From Properties]] | Maps document properties to drawing title block text fields via a GUI dialog |

---

**Requirements for all scripts in this category:**
- CATIA V5 running
- Python >= 3.10
- pycatia >= 0.8.3

> Active-document scripts require an open CATDrawing. Batch scripts only require a folder of CATDrawing files.
