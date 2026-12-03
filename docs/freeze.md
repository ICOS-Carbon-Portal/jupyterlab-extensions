# Freezing a notebook directory

This page is the reference behind [Getting started](index.md). Freeze
prepares a folder of notebooks for publication with a persistent
identifier (PID), as a package that can be rebuilt and run later. Read
Getting started first for the basic steps, and see
[What happens next](index.md#what-happens-next) for where Freeze is
going. In the report, the collapsed **Details** section at the end of
step 2 shows the rest of what Freeze found, such as the base image and
the packages each notebook uses.

## Choosing files

Step 1 of the report shows everything in the folder, subfolders
included, with a checkbox per file. Ticked files go into the package at
the same place they sit in your folder.

Every file starts ticked, except hidden ones: a file whose name, or the
name of a folder it sits in, starts with a dot, such as `.env`. Those
start unticked because they often hold passwords or keys. Notebooks,
dependency files and your own code that a notebook imports carry a
label in the tree, so you can see what the notebooks rely on before you
untick anything.

Some things are never listed and never packaged: the
`.ipynb_checkpoints`, `__pycache__`, `.git`, `.virtual_documents` and
`.icos-freeze` folders, and `.DS_Store`, zip and `.pyc` files. The
package writes its own `Dockerfile`, `.dockerignore`,
`docker-compose.yml`, `icos-freeze.json` and `HOW_TO_RUN.md`, so files
with those names at the top of your folder are left out, and the report
lists them under **Left out**.

Your ticks are remembered for each folder, even after you close the
report or reload the page. A file added later starts ticked.
**Reset to recommended** puts the starting ticks back and forgets your
choices.

Changing a tick checks the report again, and only ticked files count.
If you untick your own code that a notebook imports, such as a
`helper.py`, it shows up as a missing package, because the package
would no longer hold it.

A notebook over 100 MB, or one that cannot be read, is listed as not
checked. It is still packaged if ticked, but Freeze did not look at its
imports or install cells.

## requirements.txt is the contract

The `requirements.txt` in the folder you freeze says which packages go
on top of the base image, the image your JupyterLab runs on. The
rebuilt environment gets exactly the versions you list there. What you
happen to have installed in your own environment does not change that.

### The rules

Freeze is blocked until all of these hold:

- **The file exists.** An empty file is fine: it means nothing goes on
  top of the image.
- **Every line is an exact pin.** Write `name==version`. Extras are
  fine, as in `pkg[extra]==1.0`. These are refused, and the report
  names the lines:
    - a name with no version, such as `seaborn`
    - ranges, such as `numpy>=1.26`
    - `-r`, `-e` and other options
    - URLs
    - environment markers, such as `; python_version < "3.12"`
- **Each package appears once.** A package listed twice is refused.
- **What you installed and use is listed.** If you installed a package
  yourself, for example with `pip install`, and a ticked file uses it,
  it must be in the file. A package counts as used when a ticked
  notebook or `.py` file imports it, or an install cell in a ticked
  notebook installs it. Packages it pulled in along the way do not need
  a line.
- **Changed image packages your notebooks use are listed.** If a
  notebook imports a package the image already has, but your
  environment has a different version, for example after
  `pip install -U numpy`, list it.

Packages you installed that no ticked file uses do not block. Step 2
shows them as a warning, **Installed but not used**, and they are left
out. Freeze cannot see every use: a package run through a `!command` is
not detected. If a notebook needs one of them, add it to
`requirements.txt`. Every package listed in `requirements.txt` is
installed, used or not.

The report says what to add. For example:

```text
rich is installed but not in requirements.txt. Add rich==13.7.0 and
freeze again.

numpy 2.4.2 is newer than the image's 2.3.1, and analysis.ipynb imports
it. Add numpy==2.4.2 to requirements.txt and freeze again.
```

### Warnings

Some differences only warn, and the freeze goes ahead: a listed version
differs from the one in your environment, or a listed package is not
installed in your environment. If a result does not reproduce later,
check these warnings first. For example:

```text
pandas: requirements.txt pins 2.3.1, but this environment has 3.0.1.
The image will have 2.3.1.
```

### Other dependency files

Files such as `environment.yml` or `requirements-dev.txt` are found and
packaged, but they do not decide what gets installed. Only
`requirements.txt` does.

## Install cells stop a freeze

Freeze refuses to run when a notebook installs packages from inside a
cell. This is the most common reason a freeze is blocked. A line is
caught when it starts with `!` or `%`, then `pip`, `pip3`, `conda` or
`mamba`, then `install`, for example:

```text
!pip install pandas
%conda install xarray
```

Someone rebuilding your work cannot see what a notebook installed for
itself, so the rebuild would miss it. Move those packages into
`requirements.txt` as `name==version`, install them in your
environment, and freeze again.

For example, this line in a notebook cell:

```text
!pip install pandas==2.2.2
```

becomes this line in `requirements.txt`: `pandas==2.2.2`.

The check only reads the text of ticked notebooks, whether or not the
cell was ever run. An install through `subprocess`, one written as
`!python -m pip install`, or a command built up in a variable slips
past it. Those installs still break a rebuild; they are just not
caught.

## Other reasons a freeze is refused

- **A version conflict.** A notebook pins a package to one version and
  a dependency file in the folder pins it to another. The report shows
  each conflict with a button per version, so you can see the edit
  that settles it.
- **An unknown base image.** If the server does not report which image
  it runs on, there is nothing to build on. If you see this on the ICOS
  Hub, report it.

Two more can appear when you click **Download package**:

- **The folder cannot be written to.** Freeze writes its files into
  `.icos-freeze/` inside the folder (see
  [Where Freeze writes](#where-freeze-writes)). In a folder you can
  only read, such as a shared project folder, this fails. Copy the work
  into a folder of your own and freeze it there.
- **The package name has no letter or digit.** See
  [The package name](#the-package-name).

## The package name

You make the name up in step 3. It becomes the zip name,
`<name>.zip`. It is cleaned up: capitals become lowercase, anything
other than letters, digits and underscores becomes `_`, and it is cut
to 64 characters. `My Run 2` becomes `my_run_2`. A name must contain at
least one letter or digit.

The name carries no date or time. To keep two packages apart, give
them different names.

The **Download package** button stays disabled until the package can be
made, and a line under it says why: a red problem in step 2, the report
still updating after a change, or no name typed yet.

## Notebook outputs

**Clear notebook outputs in the package** starts ticked and is
remembered for each folder. When ticked, the notebook copies in the
package lose their outputs and run counters. Code and text stay. Your
own notebooks are never changed. A notebook that cannot be read, or is
over 100 MB, is copied as it is.

Clearing makes the package smaller, keeps access keys, paths and data
previews in outputs from leaking, and means a rebuild has to produce
its results from scratch. Untick it when the package should keep your
results so they can be compared later.

## Where Freeze writes

Freeze leaves your own files alone, and opening the report writes
nothing. When you download a package, Freeze writes its files into a
hidden folder, `.icos-freeze/`, inside the folder you froze. Each zip
you download is kept there too, so you can use it later without
freezing again. Downloading again under the same name replaces that
zip.

The file browser does not show folders whose names start with a dot. To
see it, open a terminal in the folder and run `ls -a`. JupyterLab also
has **View > Show Hidden Files**, but that item only appears when the
server allows hidden files.
