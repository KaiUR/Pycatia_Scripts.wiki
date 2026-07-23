# Process Document Scripts

Scripts in this category require an open CATProcess document.

| Script | Description |
|---|---|
| [[Check Operation Parameters Against Limits]] | Checks all operation parameters against predefined min/max limits and flags violations |
| [[Export NC Program Names To CSV]] | Exports all manufacturing program names and descriptions to CSV |
| [[Export Process Table Parameters]] | Exports machining parameters from all operations to an Excel file |
| [[Export Resource List]] | Exports the names of all resources in a process document to CSV |
| [[Export Tool List From Process]] | Exports all cutting tools from a process document to Excel |
| [[Manage Program Names And Comments]] | Reviews the machining tree and sets program and operation names and comments from template lists; builds and renumbers program names; sets PP instructions; group edits over several rows; checks stepover, depth of cut and part offset against editable limits |
| [[Manage Tooling Catalog]] | Spreadsheet-style editor for NC tooling catalogs; edit tools in a grid and build the .catalog |
| [[Rename Operations From Tool Name]] | Automatically renames each operation to match the assigned tool name |

---

**Requirements for all scripts in this category:**
- CATIA V5 running with an open CATProcess document
- Python >= 3.10
- pycatia >= 0.10.0
