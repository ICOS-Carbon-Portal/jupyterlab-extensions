# Getting started with Freeze

This guide is intended for ICOS Jupyter Hub users who want to publish
their work so that others can reproduce and cite it. It walks you
through the process of creating a downloadable, reproducible package
from your notebooks and associated files in a few simple steps. For
more detailed instructions, see the [full Freeze guide](freeze.md).

## What Freeze does

Freeze helps you prepare your work for publication by capturing your
notebooks, associated files, and software environment in a reproducible
package. This allows others to run, verify, and build upon your work in
the future.

The resulting package is a ZIP file containing your notebooks, any
additional files you choose to include, and the instructions needed to
recreate the software environment in which your notebooks were
developed.

Freeze is the first step towards publishing your work with a persistent
identifier (PID), a stable reference that allows others to find and
cite your work over time. Currently, additional manual steps and
testing are required before the package can be published and assigned
a PID.

Freeze does not execute your notebooks, modify your existing files, or
upload anything.

## Before you start

Check these points first. Most refused freezes come from one of them.

1. **One folder holds the work.** Put the notebooks, and any data or
   `.py` files they use, in one folder. Subfolders are fine.
2. **The folder has a `requirements.txt`.** This plain text file lists
   the extra packages your notebooks need, beyond what the Hub already
   provides, one package per line with its exact version. If you
   installed nothing yourself, an empty file is fine, but the file must
   be there.
3. **No install cells in the notebooks.** Remove lines such as
   `!pip install pandas` or `%conda install xarray` from your notebooks.
   Put those packages in `requirements.txt` instead, and install them
   in your environment, for example with `pip install` in a terminal.
4. **Your notebooks work.** Freeze packages the files as they are, so
   make sure the notebooks run in the Hub first.

A `requirements.txt` looks like this:

```text
pandas==2.2.2
rich==13.7.0
```

!!! note
    You do not have to get `requirements.txt` right on the first try.
    If something is missing or written the wrong way, the report tells
    you which line to add or fix, with the version to use.

## Find the Freeze button

The **Freeze** button sits in the menu bar at the top of JupyterLab,
right after **Help**. It looks like a menu item, with a few small
snowflakes around the word.

<br>
<center>
<img src="img/freeze_button.png" width=600 alt="The Freeze button in the JupyterLab menu bar, right after Help">
</center>
<br>

Freeze works on the folder that is open in the file browser on the
left, so open the right folder before you click it.

When you hold the mouse over the button, a small **?** appears at its
right edge. Click it to open this guide.

!!! note
    If you do not see the button, restart your server: go to
    **File → Hub Control Panel**, click **Stop My Server**, then
    **Start My Server**. If it is still missing, the environment you
    picked does not include Freeze.

## Freeze your folder

1. In the file browser on the left, open the folder you want to freeze.
2. Click **Freeze** in the menu bar.
3. If you have open files with unsaved changes, an **Unsaved changes**
   window lists them. Click **Save and freeze**.
4. Wait a few seconds. The screen ices over while Freeze reads your
   folder and your environment. This is normal.

When the ice clears, the report opens. Its title is **Freeze:**
followed by the path of your folder, for example
`Freeze: projects/my_analysis`, or `Freeze: /` for the top folder of the
file browser. Opening the report does not change anything on disk.

## Check the report

The report has three numbered steps. At the top, the
**How freeze works** link opens the full guide.

### 1. Review the selection

This step shows every file in the folder as a tree, with a checkbox
for each file. Ticked files go into the package.

- Untick what the package does not need, such as large data files.
- Files whose names start with a dot, such as `.env`, start unticked,
  because they often hold passwords or keys. Leave them unticked unless
  you are sure.
- **Reset to recommended** puts the starting ticks back.

Freeze remembers your ticks for this folder. See
[Choosing files](freeze.md#choosing-files) for more.

### 2. Resolve the reported issues

Problems in red stop the package from being made. Warnings do not. Fix each red problem as the message says,
for example by adding a line to `requirements.txt`, then save the file,
close the report, and click **Freeze** again.

When nothing is in the way, this step says **Nothing prevents the
package from being created.**

### 3. Create the package

1. Leave **Clear notebook outputs in the package** ticked, unless the
   package should keep your results so they can be compared later.
   Your own notebooks are not changed either way.
2. Type a name in the **Package name** field, for example
   `my_analysis`.
3. Click **Download package**, or press **Enter** in the name field.

Your browser downloads `<name>.zip`, and a note below the button
confirms it. Click **Close** to close the report.

!!! note
    Normally a copy of the zip is also kept in a hidden folder called
    `.icos-freeze` inside the folder you froze. The file browser does
    not show it, but you can use that copy later without freezing
    again.

## What happens next

!!! note "Coming"
    The steps below are where Freeze is going. They are not built yet.
    Today, Freeze ends with the downloaded package.

Once you are sure of the package, the plan is:

1. You add information about where the work comes from.
2. Freezing then lets ICOS know that the package is ready to receive a
   PID.
3. ICOS assigns the PID, so the work can be found, reproduced and cited.

## If Freeze refuses or warns

- **A notebook installs packages from a cell.** Move those packages
  into `requirements.txt`. See
  [Install cells stop a freeze](freeze.md#install-cells-stop-a-freeze).
- **`requirements.txt` is missing, or a line is not `name==version`.**
  Add the file, or fix the line the report names. See
  [requirements.txt is the contract](freeze.md#requirementstxt-is-the-contract).
- **A package is installed but not in `requirements.txt`.** Add the
  line the report suggests. See [The rules](freeze.md#the-rules).
- **A version conflict.** A notebook and a dependency file ask for
  different versions of the same package. See
  [Other reasons a freeze is refused](freeze.md#other-reasons-a-freeze-is-refused).
- **Installed but not used.** This is only a warning: those packages
  are left out of the package. If a notebook does need one, add it to
  `requirements.txt`. See [The rules](freeze.md#the-rules).
- **The download button stays disabled.** A line below it says why: a red
  problem in step 2, the report still updating, or no name typed yet.
  See [The package name](freeze.md#the-package-name).

!!! warning
    Freeze uses the files as they are saved on disk. If you click
    **Freeze saved versions** in the **Unsaved changes** window, your
    unsaved edits are not in the package.
