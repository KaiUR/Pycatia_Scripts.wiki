# Writing Scripts

Scripts in this collection are run through [CatiaMenuWin32](https://github.com/KaiUR/CatiaMenuWin32), which verifies each script's integrity before running it. **Never ask users to edit a script directly** — the app checks the SHA hash of every downloaded script against GitHub before launching it. A script that has been locally modified will fail the integrity check and the app will refuse to run it. User-configurable settings must be stored outside the script file using the [persistent data pattern](#persistent-data) described below.

---

## Folder Structure

Scripts must be placed in a subfolder — the subfolder name becomes the tab name in the app:

```
Any_Document_Scripts\
Drawing_Document_Scripts\
Part_Document_Scripts\
Process_Document_Scripts\
Product_Document_Scripts\
Shape_Generation_Scripts\
Utility_Scripts\
```

The `setup\` folder is reserved for `requirements.txt` and `templates\` and is never shown as a tab.

---

## Required Header

Every script must begin with a structured metadata header. CatiaMenuWin32 reads this to display the script name, purpose, and description on the button and in the Script Details panel:

```python
'''
    -----------------------------------------------------------------------------------------------------------------------
    Script name:    Your_Script_Name.py
    Version:        1.0
    Code:           Python3.10.4, Pycatia 0.10.0
    Release:        V5R32
    Purpose:        One line summary shown on the script button.
    Author:         Your Name
    Date:           DD.MM.YY
    Description:    Full description of what the script does, what inputs it
                    needs, and what outputs it produces. Continuation lines
                    must be indented.
    dependencies = [
                    "pycatia",
                    ]
    requirements:   Python >= 3.10
                    pycatia
                    Catia V5 running with an open part document.
    -----------------------------------------------------------------------------------------------------------------------

    Change:

    -----------------------------------------------------------------------------------------------------------------------
'''
```

### Header Rules

- Must be inside a triple-quoted string at the very top of the file
- **Purpose** — one line only; shown as the subtitle on the script button
- **Description** — full detail; continuation lines must be indented
- **dependencies** — list all pip packages the script requires
- **requirements** — describe the CATIA state needed (document type, open document, etc.)
- **Change** — required change log; add one entry per version bump with the date and a short description of what changed

---

## Naming

Use `Snake_Case_Descriptive_Name.py`. The app converts underscores to spaces automatically — `Export_Points_To_CSV.py` becomes **Export Points To CSV** on the button.

---

## Dependencies

Add any pip packages your script requires to `setup/requirements.txt`. The app's **↧ Deps** button installs them automatically.

---

## Persistent Data

> **Never ask users to edit a script to change settings or parameters.** CatiaMenuWin32 verifies the SHA hash of every downloaded script against GitHub before running it. A script edited locally will fail the integrity check and the app will refuse to run it. All user-configurable data must be stored outside the script file.

### Where to Save Data

Store settings in a per-script folder under `%APPDATA%\pycatia_scripts\`:

```
%APPDATA%\pycatia_scripts\<Your_Script_Name>\user_settings.json
```

Use the script filename (without `.py`) as the folder name. This keeps each script's data isolated and easy to locate or clean up.

### Implementation Pattern

Define your hardcoded defaults at the top of the `if __name__ == "__main__":` block, load the saved file over them, then save after the user confirms:

```python
import os
import json

SETTINGS_DIR  = os.path.join(os.environ['APPDATA'], 'pycatia_scripts', 'Your_Script_Name')
SETTINGS_FILE = os.path.join(SETTINGS_DIR, 'user_settings.json')

# --- In your dialog __init__ ---
hardcoded_defaults = {
    "my_param":     "10.0",
    "another_param": "5.0",
}
settings = hardcoded_defaults.copy()

if os.path.exists(SETTINGS_FILE):
    try:
        with open(SETTINGS_FILE, 'r') as f:
            settings.update(json.load(f))
    except:
        pass  # Fall back to hardcoded defaults on corrupt or missing file

# Pre-fill dialog fields from settings ...

# --- After user clicks OK ---
if not os.path.exists(SETTINGS_DIR):
    os.makedirs(SETTINGS_DIR)

current_data = {
    "my_param":     dlg.my_field.GetValue(),
    "another_param": dlg.other_field.GetValue(),
}
with open(SETTINGS_FILE, 'w') as f:
    json.dump(current_data, f, indent=4)
```

### Rules

- Always define `hardcoded_defaults` in the script — these are the factory defaults used when no saved file exists
- Wrap the file read in `try/except` and fall back to defaults if the file is corrupt or unreadable
- Create the directory before writing: use `os.makedirs(SETTINGS_DIR)` after checking it does not exist
- Save only on successful completion (when the user clicks OK), not on cancel or error

### Provide a Clear Saved Button

Any script that saves settings should include a **Clear Saved** button in its dialog. This lets users delete the settings file and return to factory defaults without needing to edit or touch any files:

```python
def on_clear_saved(self, event):
    if os.path.exists(SETTINGS_FILE):
        os.remove(SETTINGS_FILE)
        # Reset all dialog fields back to hardcoded_defaults values
    else:
        wx.MessageBox("No saved settings file found.", "Information", wx.OK | wx.ICON_INFORMATION)
```

See [[Involute Gear Generator]] and [[Check Operation Parameters Against Limits]] for complete working examples.

---

## Raising Dialogs Above CATIA

CATIA holds the Windows foreground lock, so a plain `wx.Dialog` will appear **behind** the CATIA window. Every script that shows a dialog must include the `_bring_to_front` helper and call it via `wx.CallAfter` before `ShowModal()`:

```python
import ctypes

def _bring_to_front(window):
    u32 = ctypes.windll.user32
    hwnd = window.GetHandle()
    fg_hwnd = u32.GetForegroundWindow()
    fg_tid = u32.GetWindowThreadProcessId(fg_hwnd, None)
    our_tid = ctypes.windll.kernel32.GetCurrentThreadId()
    if fg_tid != our_tid:
        u32.AttachThreadInput(fg_tid, our_tid, True)
    u32.SetWindowLongW(hwnd, -20, u32.GetWindowLongW(hwnd, -20) | 0x0008)
    u32.BringWindowToTop(hwnd)
    u32.SetForegroundWindow(hwnd)
    if fg_tid != our_tid:
        u32.AttachThreadInput(fg_tid, our_tid, False)
```

Call it at the show site — **not** before `ShowModal`:

```python
dlg = ScriptDialog(None)
wx.CallAfter(_bring_to_front, dlg)   # scheduled into ShowModal's event loop
result = dlg.ShowModal()
```

`wx.CallAfter` schedules the call to run during `ShowModal`'s event loop, at which point the dialog is already visible and has a valid window handle. Calling `_bring_to_front` before `ShowModal` does nothing — the window does not exist yet.

`wx.STAY_ON_TOP` alone is not sufficient because it cannot override the foreground lock that CATIA holds. It can still be added to the dialog style as a secondary layer to prevent CATIA from covering the dialog after it has been raised, but `_bring_to_front` is the primary mechanism.

All dialog templates in `setup/templates/` already include this helper.

---

## Templates

Ready-to-use starting points are in `setup/templates/` in the repository. See [[Script Templates]] for the full table and step-by-step guide.

---

## Common Functions

`setup/templates/common_functions.py` is a reference file of helper functions that appear across many scripts in the collection. Copy the functions you need directly into your own script — do not import the file.

Included functions:

| Function | Category | Used in |
|---|---|---|
| `searchHybridBody` | Geometric set navigation | Most Part Document scripts |
| `searchHybridBodyWithPath` | Geometric set navigation | Scripts that report set paths |
| `create_datum` | Geometry operations | Isolate / datum-ise hybrid shapes |
| `collect_all_names` | Geometry operations | Recursive name audits |
| `normalize_vector`, `dot_product`, `cross_product`, `are_collinear` | Coordinate maths | Geometry measurement scripts |
| `coords_relative_to_axis` | Coordinate maths | Axis-relative measurement |
| `get_path` | File input | Scripts with a file-picker dialog |

All Part Document templates already include `searchHybridBody` and `create_datum`. See [[Common Functions]] for the full reference with signatures and usage examples.

---

## Using pycatia Enums

Never hardcode raw integers for CATIA enum constants. Import the enum class from `pycatia.enumeration.enums` and use it by name — magic numbers are unreadable and break silently when a value changes.

```python
from pycatia.enumeration.enums import CatVisPropertyShow

# Good
selectionSet.vis_properties.set_show(CatVisPropertyShow.catVisPropertyNoShowAttr)

# Bad
selectionSet.vis_properties.set_show(1)
```

Always import from `pycatia.enumeration.enums`, not the `pycatia` top level. Both resolve, but a single consistent path keeps imports greppable:

```python
# Good
from pycatia.enumeration.enums import CatHoleType, CatLimitMode

# Avoid
from pycatia import CatHoleType
```

The enum members are `IntEnum`, so they can be passed straight to any pycatia property or method that expects an `int` — a trailing `.value` is unnecessary.

### Getters that return a tuple

Several `VisPropertySet` getters return a **tuple** of `(status, value...)` rather than a bare value, matching the CATIA API where the status is the return value and the data is an out-parameter:

| Method | Returns |
|---|---|
| `get_show()` | `(status, show)` |
| `get_real_color()` | `(status, r, g, b)` |
| `get_real_width()` | `(status, width_index)` |
| `get_real_line_type()` | `(status, line_type_index)` |
| `get_real_opacity()` | `(status, opacity)` |

> **Note:** `get_show()` changed to a tuple in pycatia **0.9.3**. Code written against earlier versions that compares the result directly to an integer will silently stop working — the comparison never matches, so the script takes the wrong branch without raising an error.

Index `[0]` for the status and check it against `CatVisPropertyStatus` before trusting the value:

```python
from pycatia.enumeration.enums import CatVisPropertyShow, CatVisPropertyStatus

status, show = vis_properties.get_show()

if status == CatVisPropertyStatus.catVisPropertyDefined:
    if show == CatVisPropertyShow.catVisPropertyShowAttr:
        ...                                                     # Element is visible
```

---

## Linting

CI runs **[ruff](https://docs.astral.sh/ruff/)** on every push and pull request against `main`. Scripts must pass before merging.

### Rules enforced

| Category | What is checked |
|---|---|
| `E` — pycodestyle | Syntax errors, indentation, whitespace, statement structure |
| `F` — pyflakes | Undefined names, unused imports, redefined variables |

### What is ignored

| Rule | Reason |
|---|---|
| `E501` | Line length — scripts use right-aligned inline comments; not enforced |

### Common things that will fail

| Rule | Example | Fix |
|---|---|---|
| F401 | `from pathlib import Path` — never used | Remove the import |
| F821 | `x = left + 1` where variable was renamed | Check all references after renaming |
| F841 | `app = wx.App(None)` — return value unused | Rename to `_app = wx.App(None)` |
| E701 | `if name: datum.name = name` | Split to two lines |

### Running locally

```
pip install ruff
ruff check .
```

The `setup/` and `.github/` directories are excluded from all checks.

---

## Contributing Scripts

See [CONTRIBUTING.md](https://github.com/KaiUR/Pycatia_Scripts/blob/main/CONTRIBUTING.md) for full contribution guidelines including pull request process and code style.
