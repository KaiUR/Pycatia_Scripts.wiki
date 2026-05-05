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

Or install manually:

```
pip install pycatia
pip install wxPython
pip install xlsxwriter
```

> **Note:** `wxPython` is only required for scripts that show dialogs. `xlsxwriter` is only required for `Export_Process_Table_Parameters.py`.

---

## 3. Configure CATIA V5

CATIA V5 must be running before any script is executed. The scripts connect to the active CATIA session automatically via the pycatia COM interface.

No special CATIA configuration is required beyond having a compatible document open (see each script page for document type requirements).

---

## 4. Running a Script

Scripts can be run in several ways:

**From the command line:**
```
python path\to\script.py
```

**From the CATIA Macro Manager:**
1. In CATIA, go to **Tools → Macros → Macros...**
2. Set the macro library path to your local copy of the scripts folder
3. Select the script and click **Run**

> **Note:** Ensure CATIA has an appropriate document open before running. Each script specifies its document type requirement at the top of the file.

---

## 5. Updating

To update pycatia and other dependencies run:

```
setup\update.bat
```

Or manually:

```
pip install --upgrade pycatia wxPython xlsxwriter
```
