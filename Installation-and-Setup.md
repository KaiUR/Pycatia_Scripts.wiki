# Installation and Setup

## 1. Install Python

Download and install Python 3.10 or later from [python.org](https://www.python.org/downloads/).

During installation, make sure to check **"Add Python to PATH"**.

---

## 2. Install Dependencies

Open a command prompt and run the setup script included in the repository:

```
setup\setup.bat
```

Or install from the included requirements file:

```
pip install -r setup\requirements.txt
```

> **Note:** `wxPython` is only required for scripts that show dialogs. `xlsxwriter` is only required for `Export_Process_Table_Parameters.py`.

---

## 3. Configure CATIA V5

CATIA V5 must be running before any script is executed. The scripts connect to the active CATIA session automatically via the pycatia COM interface.

No special CATIA configuration is required beyond having a compatible document open (see each script page for document type requirements).

---

## 4. Running a Script

Scripts run standalone — no special launcher is required. They can be run in several ways:

**From the command line:**
```
python path\to\script.py
```

**From the CATIA Macro Manager:**
1. In CATIA, go to **Tools → Macros → Macros...**
2. Set the macro library path to your local copy of the scripts folder
3. Select the script and click **Run**

**Using CatiaMenuWin32 (optional):**

[CatiaMenuWin32](https://github.com/KaiUR/CatiaMenuWin32) is a native Windows launcher that syncs scripts directly from this repository and presents them as clickable buttons — no path setup required. See its own documentation for installation.

> **Note:** Ensure CATIA has an appropriate document open before running. Each script specifies its document type requirement at the top of the file.

---

## 5. Updating

To upgrade all dependencies to their latest versions, run the included update script:

```
setup\update.bat
```

Or run pip directly against the requirements file:

```
pip install -r setup\requirements.txt --upgrade
```

The `--upgrade` flag tells pip to check for newer versions of each package and install them, even if the package is already installed. Without it, pip skips packages that are already present at any version.
