# Kill CATIA Processes

**File:** `Utility_Scripts/Kill_CATIA_Processes.py`  
**Version:** 1.0  
**Document Type:** None required

---

## Description

Force-closes all running CATIA (`CNEXT.exe`) processes using `taskkill`. Use this when CATIA is running but scripts fail to connect with the error:

```
CATIAApplicationException: Is there an active document?
```

This error occurs when a previous CATIA session left a stale COM server entry in the Windows Running Object Table (ROT). Python connects to the dead instance instead of the currently running one. Killing all CATIA processes clears the stale entry, allowing a fresh start without rebooting.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| wxPython | >= 4.2.5 |
| pycatia | Not required |
| Open document | Not required |

---

## Usage

1. Run the script
2. A warning dialog will appear — confirm that you want to close all CATIA processes
3. All `CNEXT.exe` processes are terminated
4. Reopen CATIA and your document, then run your script again

---

## Notes

- **All unsaved work will be lost** — the script force-kills processes without saving
- If no CATIA processes are found, a message confirms this and the script exits cleanly
- This script does not require CATIA to be running and does not use pycatia
