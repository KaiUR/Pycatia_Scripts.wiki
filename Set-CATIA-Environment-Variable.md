# Set CATIA Environment Variable

**File:** `Utility_Scripts/Set_CATIA_Environment_Variable.py`  
**Version:** 1.0  
**Document Type:** None required

---

## Description

Adds or updates any key=value entry in CATIA V5 environment files for selected versions. Scans `C:\ProgramData\DassaultSystemes\CATEnv\` for installed versions. A dialog lets you select which versions to update, enter a variable name and value, and choose whether to add the key if it is not already present in the environment file. Changes are written directly to the `.txt` environment files.

Useful for setting `CATTemp`, `CATReport`, `CATReferenceSettingPath`, or any other CATIA environment variable across multiple versions at once.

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
2. Select the versions to update (all selected by default)
3. Enter or choose a variable name from the dropdown (common keys are pre-listed)
4. Enter the value
5. Choose whether to add the key if it is not already present
6. Click **Apply**
7. A results summary lists the outcome for each version

---

## Common Keys

| Key | Purpose |
|---|---|
| `CATTemp` | Temporary session files folder |
| `CATReport` | Batch reports and logs folder |
| `CATUserSettingPath` | User settings (CATSettings) folder |
| `CATReferenceSettingPath` | Read-only reference settings folder |
| `CATNoStartDocument` | Set to `yes` to suppress the blank document on startup |
| `CATInstallPath` | CATIA installation directory |

---

## Notes

- The environment files are in `C:\ProgramData\DassaultSystemes\CATEnv\` and may require Administrator privileges to write; the script reports a permission error if access is denied
- If a key already has the correct value, the script reports "Already set — no change needed" and does not modify the file
- If **Add key if not already present** is unchecked and the key does not exist in the file, the version is skipped
- Restart CATIA for changes to take effect
