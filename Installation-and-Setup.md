# Installation and Setup

## 1. Get the Scripts

Choose one of the following methods to get the scripts onto your machine.

---

### Option A — Clone with Git (recommended)

If you have [Git](https://git-scm.com/) installed, open a terminal in the folder where you want the scripts and run:

```
git clone https://github.com/KaiUR/Pycatia_Scripts.git
```

This creates a `Pycatia_Scripts` folder containing all scripts. You can update to the latest version at any time by running `git pull` inside that folder.

---

### Option B — GitHub Desktop

1. Install [GitHub Desktop](https://desktop.github.com/)
2. Go to **File → Clone repository → URL**
3. Enter `https://github.com/KaiUR/Pycatia_Scripts` and choose a local path
4. Click **Clone**

To update later, open the repo in GitHub Desktop and click **Fetch origin** → **Pull**.

---

### Option C — Download as ZIP (no Git required)

1. Go to [github.com/KaiUR/Pycatia_Scripts](https://github.com/KaiUR/Pycatia_Scripts)
2. Click the green **Code** button → **Download ZIP**
3. Extract the ZIP to a folder of your choice

> **Note:** With this method you will need to re-download the ZIP manually to get updates.

---

### Option D — Download a single script

If you only need one script, open it on GitHub, click the **Raw** button, then right-click → **Save as** to download just that file.

---

## 2. Install Python

Download and install Python 3.10 or later from [python.org](https://www.python.org/downloads/).

During installation, make sure to check **"Add Python to PATH"**.

---

## 3. Install Dependencies

Open a command prompt in the scripts folder and run the included setup script:

```
setup\setup.bat
```

Or install directly with pip:

```
pip install -r setup\requirements.txt
```

> **Note:** `wxPython` is only required for scripts that show dialogs. `xlsxwriter` is only required for scripts that export to Excel.

---

## 4. Virtual Environment (optional)

Using a virtual environment keeps the script dependencies isolated from your global Python installation. This is optional but recommended if you use Python for other projects.

**Create and activate a virtual environment:**

```
python -m venv venv
venv\Scripts\activate
```

Once activated, your terminal prompt will show `(venv)`. Install dependencies as normal:

```
pip install -r setup\requirements.txt
```

To deactivate the environment when you are done:

```
deactivate
```

> **Tip:** You will need to activate the virtual environment each time you open a new terminal before running scripts. If you use CatiaMenuWin32, point it at the Python executable inside `venv\Scripts\python.exe`.

---

## 5. Configure CATIA V5

CATIA V5 must be running before any script is executed. The scripts connect to the active CATIA session automatically via the pycatia COM interface.

No special CATIA configuration is required beyond having a compatible document open (see each script page for document type requirements).

---

## 6. Running a Script

Scripts run standalone — no launcher is required.

**From the terminal:**
```
python path\to\script.py
```

**By double-clicking in File Explorer:**

Scripts can be run directly by double-clicking the `.py` file in File Explorer, provided Python is associated with `.py` files (it is by default if you checked "Add Python to PATH" during installation). CATIA must already be running before you double-click.

**Using CatiaMenuWin32 (optional):**

[CatiaMenuWin32](https://github.com/KaiUR/CatiaMenuWin32) is a native Windows launcher that syncs scripts directly from this repository and presents them as clickable buttons — no path setup required. See its own documentation for installation.

> **Note:** Ensure CATIA has an appropriate document open before running. Each script specifies its document type requirement at the top of the file.

---

## 7. Updating

To upgrade all dependencies to their latest versions:

```
setup\update.bat
```

Or run pip directly:

```
pip install -r setup\requirements.txt --upgrade
```

If you cloned or used GitHub Desktop, pull the latest scripts at the same time:

```
git pull
```
