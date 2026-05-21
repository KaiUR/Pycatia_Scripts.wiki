# Process Document Scripts

Scripts in this category require an open CATProcess document.

| Script | Description |
|---|---|
| [[process-document/Check Operation Parameters Against Limits]] | Checks all operation parameters against predefined min/max limits and flags violations |
| [[process-document/Export NC Program Names To CSV]] | Exports all manufacturing program names and descriptions to CSV |
| [[process-document/Export Process Table Parameters]] | Exports machining parameters from all operations to an Excel file |
| [[process-document/Export Resource List]] | Exports the names of all resources in a process document to CSV |
| [[process-document/Export Tool List From Process]] | Exports all cutting tools from a process document to Excel |
| [[process-document/Rename Operations From Tool Name]] | Automatically renames each operation to match the assigned tool name |

---

**Requirements for all scripts in this category:**
- CATIA V5 running with an open CATProcess document
- Python >= 3.10
- pycatia >= 0.9.5
