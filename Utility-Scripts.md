# Utility Scripts

Scripts in this category are standalone utilities that do not require an open CATIA document. They are used to manage the CATIA environment and resolve common setup issues.

| Script | Description |
|---|---|
| [[Clear Script Settings]] | Delete all persistent saved settings for pycatia_scripts, resetting every script to factory defaults |
| [[Configure CATIA Version Settings]] | Configure per-version settings paths and window titles for all installed CATIA V5 versions |
| [[Kill CATIA Processes]] | Force-closes all running CATIA processes to clear stale COM registrations |
| [[Toggle CATIA No Start Document]] | Add or remove CATNoStartDocument=yes in CATIA V5 environment files to control blank document on startup |

---

**Requirements for all scripts in this category:**
- Python >= 3.10
- wxPython >= 4.2.5

> No CATIA V5 installation or open document is required. See individual script pages for any additional requirements.
