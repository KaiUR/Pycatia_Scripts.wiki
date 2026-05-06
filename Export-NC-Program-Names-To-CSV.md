# Export NC Program Names To CSV

**File:** `Process_Document_Scripts/Export_NC_Program_Names_To_CSV.py`  
**Version:** 1.0  
**Document Type:** CATProcess

---

## Description

Cycles through all part operations in the active process document and exports the name and description of every manufacturing program to a CSV file. Useful for generating a program list document or cross-referencing programs with the machine controller.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.9.5 |
| wxPython | Not required |
| Open document | CATProcess with manufacturing programs |

---

## Usage

1. Open a CATProcess document in CATIA/DELMIA
2. Run the script — no user input is required
3. A file named `NC_Program_List.csv` is created in the current working directory

---

## Output

A CSV file `NC_Program_List.csv`:

```
Part Operation,Program Name,Description
"Part Operation.1","Program.1","Roughing"
"Part Operation.1","Program.2","Semi Finish"
"Part Operation.2","Program.1",""
```

> Programs with the default CATIA description ("No Description") are written with a blank description.

---

## Notes

- Requires pycatia >= 0.9.5
- If `NC_Program_List.csv` is already open in another application the script will print a permission error and exit
