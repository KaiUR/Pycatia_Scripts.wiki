# Export Process Table Parameters

**File:** `Process_Document_Scripts/Export_Process_Table_Parameters.py`  
**Version:** 1.6  
**Document Type:** CATProcess

---

## Description

Exports machining parameters from all operations in a process document to a formatted Excel file. Each Part Operation gets its own worksheet. Captures stepover, machining tolerance, depth of cut, offset on part, offset on check, and depth of cut by level for each operation.

Settings are matched by parameter name, the same way [[Manage Program Names And Comments]] reads them — the indices move between operation types, so nothing is read at a fixed index. Only the first operation of each type is walked parameter by parameter; the rest are read off remembered positions, each one checked by name before its value is trusted.

The output sheet uses a navy header row, alternating white/light-blue row bands per operation, bold programme names, and a frozen header row to aid readability.

Tested operation types: **Sweep, Pencil, Contour Driven**.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.9.5 |
| xlsxwriter | Required |
| wxPython | Not required |
| Open document | CATProcess |

---

## Usage

1. Open a CATProcess document in CATIA
2. Run the script
3. An Excel file named `Process_Table.xlsx` is created in the current working directory
4. The file opens automatically when complete

---

## Output

An Excel file `Process_Table.xlsx` with one worksheet per Part Operation. Each worksheet contains:

| Column | Contents |
|---|---|
| Program Name | Name of the manufacturing program |
| Description | Program description (blank if default) |
| Operation | Activity type (e.g. Sweep, PencilTrace, ContourDriven) |
| Tool | Tool name from the tool change |
| Stepover | Maximum distance — except contour driven, whose stepover is **Step distance**, the dialog value, and the CATIA Roughing operation, whose pass overlap is written instead, a ratio as a percentage of the tool diameter |
| MC Tolerance | Machining tolerance |
| Depth of Cut | Maximum depth of cut, or the Multi-Pass depth of cut by level — contour driven always reads **Maximum depth of cut**, because the Multi-Pass depth stays set while Multi-Pass itself is off |
| Offset on Part | Offset on part value |
| Offset on Check | Offset on check value |
| Depth of cut by level | Depth of cut by level for Multi-Pass |

---

## Adding Support for New Operation Types

If you encounter a new operation type where some columns are blank, use the built-in debug mode to discover the correct parameter names:

1. Open the script and set `DEBUG_PARAMS = True` near the top of the main block
2. Run the script — every parameter index and name for each operation is printed to the console
3. Find your target parameters in the output and note their names
4. Add the name to the matching entry in `PARAMETER_COLUMNS`, or — where the type states a setting under its own name — add an entry to `PARAMETER_OVERRIDES` keyed on the operation type
5. Set `DEBUG_PARAMS = False` and run normally

Never map a setting on name plausibility alone — dump the parameters of a live document and watch which one moves with the dialog value, the way the contour driven stepover was settled.

> Debug mode has no impact on runtime when set to `False`.

---

## Notes

- Requires pycatia >= 0.9.5 — earlier versions have a bug that prevents this script from working
- The output file is saved to the **current working directory**, not the process document folder
- If `Process_Table.xlsx` is already open in Excel the script will fail to write — close it first
