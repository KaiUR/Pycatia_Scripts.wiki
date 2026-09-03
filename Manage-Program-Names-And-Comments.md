# Manage Program Names And Comments

**File:** `Process_Document_Scripts/Manage_Program_Names_And_Comments.py`  
**Version:** 1.6  
**Document Type:** CATProcess

---

## Description

An editor for the names and comments of a machining process. The part operations, manufacturing programs and operations of the active CATProcess are listed in one grid, each with its name, comment, tool and machining settings, so a whole job can be read and put right in one place. The settings columns are the ones [[Export Process Table Parameters]] writes to Excel — stepover, tolerance, depth of cut and offsets — alongside a warning where an operation is missing one its own type normally carries. A contour-driven operation's stepover is read from **Step distance** — the dialog value — and its depth of cut from **Maximum depth of cut**; the CATIA Roughing operation is shown as **Roughing** with its pass overlap as the stepover, a ratio as a percentage of the tool diameter.

Stepover, depth of cut and the Offset on part are checked against editable limits — see **Checks** below — and a value that is off goes on red.

Names and comments are picked from template lists rather than typed: die parts and machines for a part operation, headings for a divider, machining descriptions for a program or an operation. Program names are assembled from the job — programmer, project, die, revision and die part — and renumbered part operation by part operation. Program comments are composed from the tool, the description and the two offsets, so a comment always says what the tool is, what it is doing and what it is cutting to.

Edits are staged in place — the **Name**, **Comment** and **PP instruction** columns show what each row is heading for, coloured green while it waits — and the document is untouched until **Apply** is pressed.

---

## Requirements

| Requirement | Value |
|---|---|
| Python | >= 3.10 |
| pycatia | >= 0.10.0 |
| wxPython | Required |
| xlsxwriter | Not required |
| Open document | CATProcess |

---

## Usage

1. Open the CATProcess in CATIA
2. Run the script — a progress bar shows each program as the tree is read
3. Check the **Job** bar — initial, project, die and revision, read from the CATPart name
4. Check **Metal thicknesses** — metal, master, die part code and spotting, per part operation
5. Double-click a row, or select one or more — Ctrl or Shift — and press **Edit selected rows**
6. Pick a name and comment, or compose one, then **Stage**
7. **Apply staged edits to CATIA** writes them straight away; save the document in CATIA to keep them

The bottom row reads like a menu bar: **Edit** and **PP instruction** drop a menu, the rest are plain buttons. Coloured to match: blue for editing, purple for auto naming, orange for the PP instruction, green for the staged edits, grey for the window.

| Button | Menu item | Does |
|---|---|---|
| **Edit** ▾ | Edit selected rows | Opens the name and comment dialog for the selected rows — one, or several as a group |
| | Metal thicknesses | Metal, master, code and spotting for each part operation |
| | Renumber programs | Numbers the programs part operation by part operation |
| | Edit templates | Adds, edits, reorders and removes the dropdown entries |
| | Edit limits | Sets the allowed stepover, pass overlap and depth of cut values the checks go by |
| | Clear saved settings | Deletes the saved files and restores the shipped templates and limits |
| **Auto name & comment** | | Names and comments whole part operations at once — see **Auto name and comment** below |
| **PP instruction** ▾ | Add blank | Inserts a blank PP instruction, set afterwards on its row, placed by what is selected — pick the program and it goes in first, pick an operation and it goes after it |
| | Add defined... | Same placement, but a dialog takes the name, comment and instruction first, so a fully defined one goes in in one step |
| | Remove | Deletes the selected PP instruction |
| **Clear staged edits** | | Drops the staged values on the selected row, so it shows the document again |
| **Apply staged edits** | | Writes every staged value, without asking to confirm |
| **Refresh from CATIA** | | Reads the whole tree again, behind the progress bar |
| **Help** | | The whole of this page, inside the script |
| **Close** | | Closes the window |

Adding or removing a PP instruction changes the document straight away — creating or deleting an activity cannot be staged — so where staged edits are waiting they are confirmed lost first, because the tree is read again afterwards. A **program** cannot be created or deleted through automation (the V5 automation API has no method for it), so there is no add or remove for programs: make and delete those in CATIA, and name and organise them here.

---

## Group edits

Select several rows of one kind — programs with programs, operations with operations — and **Edit selected rows** opens one dialog for the lot. Only what is actually changed in the dialog is applied, so opening a group and staging with the name untouched renames nothing:

- **A built name numbers on in sequence.** Press **Use as name** and the first program takes that number, the next the next, and so on down the selection. Dividers keep their names and take no number.
- **A composed comment is built again for each program** with its own tool and its own measured offset — the description and stage are shared, so one program's tool is never written into another's comment. Dividers get no composed comment.
- **Anything typed rather than composed** is applied to every row as it stands.

---

## Auto name and comment

**Auto name & comment** does a whole part operation the way the first one was done by hand, and stages the lot. It asks which part operations to work on — all by default.

Empty programs are read as dividers. A heading is asked for each one, from the dividers list, and the programs below it — down to the next divider — take its stage. A blank left in that list skips the divider and leaves the programs under it for you.

Each real program is then given:

- **a name** built from the job, numbered in sequence per part operation;
- **a comment** composed from its tool, the stage and the machined offset;
- **operation names** from the stage and each operation's own shape — a finish contour program gives `FINISH CONTOUR`, a semi-finish sweep `SEMI-FINISH SWEEP`.

Nothing is written — every result is staged and reviewed like any other edit. Whatever could not be worked out is listed at the end with what to do about it: a job not filled in leaves the programs' names alone but still names the operations and comments; a program with no divider above it has no stage and is skipped; a program with no tool is commented without one.

The **Propagate to operations** button in the program editor does the same for a single program — it names every operation under it from the program's stage and each operation's shape, and stages the program itself too.

### Templates and custom entries

Both read the live lists, so anything added under **Edit templates** — a new divider heading, a new operation description, a new tool — is used straight away. An added description just gives an extra exact match to aim for; where no list entry fits, the name is still composed from the stage and the shape, so a missing entry never blocks the naming.

The one thing that is **not** driven by the lists is the stage itself. A divider heading, or a program comment, yields a stage only when it carries a stage word the script knows — `Z-LEVEL`, `Z CHECK`, `SEMI-FINISH` (or `SEMI FINISH`), `ROUGHING` or `FINISH`. So a custom heading such as `*** ADDITIONAL PROGRAMS ***` or `*** OPTIONAL PROGRAMS ***` carries no stage: the programs under it are reported as having no stage and left for you, rather than being named to the wrong one. Give a divider a heading that contains a known stage word — or name those programs by hand — and they are done.

---

## Checks

Three settings are checked, and a value that is off goes on red:

| Setting | Rule |
|---|---|
| Stepover | Has to sit on the allowed list for the operation's stage — roughing 3, 2 or 1mm, semi-finish 1.5 or 1mm, finish 1 or 0.5mm |
| Roughing operation | The CATIA Roughing operation is checked on its own two rules instead, whatever its stage: a pass overlap of 50% and a depth of cut of 1, 1.5 or 2mm |
| Offset on part | Has to match what the offset rule works out from the stage, master, metal and spotting |

The stage is read from the operation's comment or name, or failing that its program's; a name CATIA gave the operation itself — `Roughing.1`, `Sweeping.3` — is its type with a counter, not a statement of the stage, so it is not read as one. Anything that cannot be worked out — no stage, no master, no metal — is not checked, so a red cell is always a value that is genuinely off.

All the allowed values are editable under **Edit limits**, as comma separated lists, and saved to `limits.json` once changed.

---

## Metal thicknesses

Every thickness found in the design parts is listed with the master it was named with and the body name it came from — the same body carries both, as `MASTER PANEL LH CP02 REV11 - UPPER IS MASTER - METAL IS 1.5mm`. Rows can be added by hand where a part states nothing, and only rows added by hand can be edited or deleted.

Below, each part operation says which row applies to it, along with its die part code and spotting:

| Part operation | Code | Metal mm | Master | Spotting mm | Spotting | Use |
|---|---|---|---|---|---|---|
| UPPER PAD (OKUMA) | UP | 1.5 | UPPER | 0.3 | built in | 1.5mm   UPPER |
| LOWER POST (MECOF) | LP | 1.5 | UPPER | | | 1.5mm   UPPER |

Picking a row in **Use** fills the thickness and master together, so they cannot come from different rows. Where the whole process turns up a single thickness, every part operation defaults to it. Two die parts of different thickness each keep their own — there is no one figure for the job.

---

## Spotting

Spotting is material left on for hand work at try out. It is set per part operation, either way:

- **built in** — the allowance is added to every offset, so finish cuts to `+0.3`, and the comment carries `SPOTTING +0.3MM BUILT IN` on its own line
- **at the machine** — the programs are unchanged and the comment tells the operator: `LEAVE 0.3MM FOR SPOTTING`

---

## Program comments

A program comment is composed rather than typed:

```
16BN SEMI-FINISH SWEEP TO +0.3MM
16BN FINISH SWEEP TO 0.0MM (M/C: -1.5MM)
```

| Piece | Where it comes from |
|---|---|
| Tool | The program's tool change, closed up for a ball nose — `T4 16 BN` becomes `16BN` |
| Description | The description list |
| `TO ...MM` | The stage: rough +2.0 or +0.7, semi-finish +0.3, finish 0.0, Z check 0.0 — the **Nominal** column in the grid |
| `(M/C: ...MM)` | The machine offset the master and metal rule gives — the stage nominal moved to this part's side — the **M/C** column in the grid, beside Nominal |

The stage figure is what the stage always means and does not move when metal comes off. The machine figure does, and is shown only when the two differ — so a part on the master side reads `TO 0.0MM` with nothing after it. The grid carries both side by side: **Nominal** for the stage, **M/C** for the machine offset.

The M/C figure is worked out from the offset rule below — the part side, the master and the metal — **not** read from the operation's own **Offset on part**. So a program whose operation is set to the wrong offset still shows the offset it ought to run to, and it is the **Offset on Part** cell going red (see **Checks**) that flags the operation that disagrees. The two are separate on purpose: M/C is what it should be, Offset on part is what it is.

A part operation comment is built from ticked lines — the job description, `UPPER IS MASTER`, `METAL IS 1.5MM`, `PROFILES ARE ...MM` with its own value box — with the master and metal lines already filled in from the design part.

---

## The offset rule

The master side is cut to nominal; the other side has the metal taken off it. `BOTH` means no metal comes off either side.

| Master | Upper parts | Lower parts |
|---|---|---|
| `UPPER` | nominal | `nominal - metal` |
| `LOWER` | `nominal - metal` | nominal |
| `BOTH` | nominal | nominal |

Worked through, metal 1.5 with `UPPER IS MASTER`:

| Stage | Upper part | Lower part |
|---|---|---|
| Z-level rough +2.0 | `TO +2.0MM` | `TO +2.0MM (M/C: +0.5MM)` |
| Rough +0.7 | `TO +0.7MM` | `TO +0.7MM (M/C: -0.8MM)` |
| Semi-finish +0.3 | `TO +0.3MM` | `TO +0.3MM (M/C: -1.2MM)` |
| Finish 0.0 | `TO 0.0MM` | `TO 0.0MM (M/C: -1.5MM)` |

Whether a part is an upper or a lower one comes from the part operation's name — name it `UPPER PAD` and it is an upper part. A name that says neither, such as `ROLLER CAM POS_01`, gets no offset, because being wrong here is wrong by the whole metal thickness.

The rule is only a fallback. Where the operations state an **Offset on part**, that is used instead and the rule is used to check it — a program whose operations disagree with its stage is reported rather than corrected.

---

## Program names

Programs are named as one token:

```
A   104   D45   03   LP   01
|   |     |     |    |    +-- program number
|   |     |     |    +------- die part code
|   |     |     +------------ revision
|   |     +------------------ die number
|   +------------------------ project number
+---------------------------- programmer initial
```

The die part code belongs to the part operation, so two part operations in one process name their programs differently — `...UP01` under the pad, `...LP01` under the post.

**Renumber programs** groups the programs under their part operations, each with its own start and step on its header row, and numbering restarts for every part operation. Type in the Number column to set any one by hand. Dividers take no number and are skipped. *Rebuild the whole name from the job settings* switches between regenerating the whole token and changing only the trailing number.

A trailing number is read as a program number only where the name is built on the job's stem. A program CATIA named itself — `Manufacturing Program.14` — ends in CATIA's own activity counter, so it is ignored and the next free number is offered instead.

---

## PP instructions

A `PPInstruction` — the activity sitting at the head of a program — cuts nothing, and carries two separate things:

| Field | Example | What it is |
|---|---|---|
| Name | `MECOF_HEAD` | What the activity is called in the tree |
| PP instruction | `head/'TCB6'` | What the post processor actually reads |

Renaming the activity does **not** change what gets posted. The instruction lives in the activity's `PP words syntax` parameter, and is set on its own row in the edit window, staged and applied like a name or a comment, and shown in its own **PP instruction** column in the grid.

Each has its own template list, **PP instruction names** and **PP instructions**, and both ship empty — the entries belong to the shop and its machines rather than to the script. Add your own under **Edit templates** and press Save to keep them; they export and import like any other list. Because they ship empty, **Reset this list** on either one empties it rather than restoring anything, and says so before it does.

---

## Adding and removing PP instructions

Under the **PP instruction** menu, and placed by what is selected the way CATIA does it — select the **program** and it goes in first, before any operation; select an **operation** and it goes straight after that operation:

- **Add blank** inserts an empty `PPInstruction`, set afterwards on its own row (pick a name and comment, set the instruction, stage and Apply).
- **Add defined...** opens a small dialog that takes the name, comment and instruction first, so a fully defined one goes in in a single step. Anything left blank in the dialog can still be set on its row afterwards.
- **Remove** deletes the selected PP instruction.

Adding or removing changes the document immediately and cannot be undone from the window, so each is confirmed first, and any staged edits are confirmed lost because the tree is read again afterwards.

**Programs cannot be added or removed here.** The V5 automation API has no method to create a manufacturing program — the only thing that comes close, `MfgActivities.Add`, needs an already-existing program object, and there is no way to make one. So programs are created and deleted in CATIA (Insert → Manufacturing Program), and this script names, comments, auto-fills, propagates and organises them.

---

## Templates

Every dropdown is fed by a list that **Edit templates** can change — die parts, machines, job descriptions, part operation comments, masters, dividers, operation descriptions, PP instruction names, PP instructions, tools and die numbers. Entries can be added, edited, reordered, sorted and removed, and whole sets exported to a file and imported again, replacing or merging. A file that does not mention a list leaves that list alone. Unticking *Use the entries built into the script* keeps only the entries added by hand; the shipped lists are always held, so any list can be put back.

---

## Colour key

| Colour | Row |
|---|---|
| Blue | Part operation |
| Pale blue | Manufacturing program |
| Cream | Operation |
| Amber | Divider — a program carrying a `*** heading ***` |
| Green | A staged Name, Comment or PP instruction, shown in place and waiting for Apply — with a darker mark on the Level column so the row is easy to find |
| Red cell | A stepover or depth of cut off the allowed values, or an Offset on part that does not match the offset rule — see **Checks** and **Edit limits** |
| Red text | A setting this operation type should have but does not |

The three tree levels run from blue down to cream, so depth reads as brightness; dividers are amber to stand out from the programs they sit among. A thin blank band sits before each part operation after the first, so each one reads as its own group — it is not a row, cannot be edited and counts for nothing.

---

## Notes

- **Nothing is written until Apply.** Edits are staged over the current values and shown in green; **Clear staged edit** puts a row back to what the document still holds. Opening a row and pressing Stage without changing anything stages nothing. Apply writes without a further prompt, so the staged values in the grid are the confirmation.
- **Reopening an edited row** brings back what was staged, not what is being replaced — the description, the stage and the offsets are all read from the staged comment.
- **Numbering counts staged names.** A program staged as `...LP05` has claimed number 5, so the next free number offered is 6 rather than a number already spoken for.
- **Placeholders** in a template — `**.**MM`, `***mm`, `0.*mm`, `POS_##` — are asked for when the edit is staged, and the template's own spelling of the unit is kept.
- **CATIA's `No Description` placeholder** is read as no comment at all.
- **The summary above the grid holds its height.** It shows two part operations and scrolls for the rest, so a process with many part operations cannot squeeze the grid out of the window.
- **Reading the tree is quick.** Only the first operation of each type is walked parameter by parameter; the rest are read off remembered positions, each one checked by name before its value is trusted, so a big process opens in a fraction of the time it used to.
- Three files live in `%APPDATA%\pycatia_scripts\Manage_Program_Names_And_Comments\`: `settings.json` holds the programmer initial and the machine, nothing else; `templates.json` holds the template lists once they have been edited; `limits.json` holds the allowed values the checks go by, once edited. **Clear saved settings** deletes all three.
- Project, die, revision, metal and master belong to the document and are read from it every run, so a part name that fails to parse can never inherit the last job's die number.
