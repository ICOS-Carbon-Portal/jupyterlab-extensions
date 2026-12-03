# Freezing a notebook directory

Freeze prepares a directory of notebooks for publication with a
persistent identifier (PID). It captures your notebooks, your dependency
files, and a recipe that rebuilds the environment those notebooks ran
in, as a package that can be rebuilt anywhere. That way the work can be
reproduced and cited later. See [What happens next](#what-happens-next)
for where this is going.

You describe what to install with a `requirements.txt` beside your
notebooks. See [requirements.txt is the contract](#requirementstxt-is-the-contract).

## Freezing

The Freeze button sits in the top bar, just right of the menu bar. It
freezes whatever directory the file browser is showing.

Two commands do the same job under the names "Freeze from current
directory" and "Freeze from selected directory". The second one asks you
for a directory path first. They are registered but not listed in the
command palette yet, so for now the button is the way in.

Freeze uses the files as they are saved on disk. If any open file in
that directory, or in a folder below it, has unsaved changes, an
"Unsaved changes" dialog lists those files first. Save and freeze, the
default, saves them and then opens the report. Freeze saved versions
carries on without saving, so those changes are not in the package.
Cancel stops. If a file cannot be saved, nothing is frozen and an error
names the files. With nothing unsaved, the report opens straight away.

While a freeze runs, the screen ices over and stops taking clicks. This
is normal: the server is reading every package in your environment, which
takes a few seconds. The ice clears when the report opens.

Opening the report writes nothing to disk. The report has three numbered
steps:

1. **Review the selection.** A tree of the files that go into the
   package (see [Choosing files](#choosing-files)). Below it, Left out
   lists your own top-level files that the package replaces.
2. **Resolve the reported issues.** Problems in red prevent the package
   from being created. Warnings do not.
   - Red problems come first: why a Dockerfile cannot be made, version
     conflicts between your notebooks and your dependency files, and
     install cells that need changing. When there are none, the step
     says "Nothing prevents the package from being created."
   - Warnings follow: packages your notebooks import that are not
     installed here, notebooks that could not be read (listed as not
     checked), differences from your environment (where the image will
     differ from what is installed here), and packages that are
     installed but not used (see [The rules](#the-rules)).
   - A collapsed Details section holds the rest: the Dockerfile, the
     base image and Python version, what you installed on top of the
     image, the dependency files found, each notebook with its
     packages, and your local code.
3. **Create the package.** Choose whether to clear notebook outputs
   (see [Notebook outputs](#notebook-outputs)), then name the package
   and download it (see [The package name](#the-package-name)).

## Choosing files

Step 1 shows everything in the folder, subfolders included, as a tree
with a checkbox per file. Ticked files go into the package at
the same place they sit in your folder. Each file and folder shows its
size.

Every listed file starts ticked, except hidden ones: a file whose name,
or the name of a folder it sits in, starts with a dot, such as `.env`.
Those start unticked because they often hold keys or passwords. Untick
what the package does not need, such as large data files.

Notebooks, dependency files at the top of the folder (such as
`requirements.txt`) and your own code that a notebook imports (such as
a `helper.py` next to it) carry a label in the tree, so you can see
what the notebooks rely on before you untick anything.

Your choices are remembered for each folder, so they are still there
when you close and reopen the report or reload the page. A file added to
the folder later starts ticked like any other. Reset to recommended puts
the starting ticks back and forgets the saved choices.

Some things are never listed and never packaged: `.ipynb_checkpoints`,
`__pycache__`, `.git`, `.virtual_documents`, `.icos-freeze`,
`.DS_Store`, zips and `.pyc` files. At the top of the folder,
`Dockerfile`, `.dockerignore`, `docker-compose.yml`, `icos-freeze.json`
and `HOW_TO_RUN.md` are not listed either, because the package writes
its own files under those names. If your folder has one of them, the
report shows it under Left out with the reason, so you can see it was
not packaged. The list stops at 5000 files, and the report warns when
it does.

Changing a tick checks the report again. Only ticked notebooks count for
install cells and version conflicts. Missing packages and your own code
are found from the imports in ticked notebooks and ticked `.py` files.
If you untick your own code that a notebook imports, it shows up as a
missing package, because the package would no longer hold it.

Your own code is not mistaken for a package to install. An import that
matches a ticked file or folder of yours is not reported as missing.

Notebooks are read in full up to 100 MB each. A notebook that is larger,
or that cannot be read, is listed as not checked. It is still copied
into the package if it is ticked, but its imports and install cells were
not looked at.

## requirements.txt is the contract

The `requirements.txt` in the folder you freeze says what goes on top
of the base image. The base image is the image your JupyterLab runs on.

The Dockerfile starts from the base image and, when the file pins
anything, installs it with `uv pip install -r requirements.txt` (or
plain `pip` when the image has no uv). The image gets exactly the
versions you pinned. What you happen to have installed in your
environment does not matter to the build.

### The rules

Freeze is blocked until all of these hold:

- **The file exists.** No `requirements.txt` means no freeze. An empty
  file is fine: it means nothing goes on top of the image.
- **Every line is an exact pin.** Write `name==version`. Extras are
  fine, as in `pkg[extra]==1.0`. These are refused, and the report
  names the lines:
  - a name with no version, such as `seaborn`
  - ranges, such as `numpy>=1.26`
  - `-r`, `-e` and other options
  - URLs
  - environment markers, such as `; python_version < "3.12"`
- **Each package appears once.** A package pinned twice is refused.
- **What you installed and use is listed.** If you installed a package
  in your environment, for example with `pip install` or
  `pip install --user`, and a ticked file uses it, that package must be
  in the file. A package counts as used when a ticked notebook imports
  it, a ticked `.py` file imports it anywhere, or an install cell in a
  ticked notebook installs it. Packages it pulled in as dependencies do
  not need a line: pip installs them.
- **Changed image packages your notebooks use are listed.** If a
  notebook imports a package the image ships, and your environment has
  a different version, pin it. This happens after something like
  `pip install -U numpy`.

Packages you installed that no ticked file uses do not block. Step 2
lists them as a warning, Installed but not used, and they are left out
of the image. Freeze cannot see every use: a package run through a
`!command` is not detected. If your notebooks need one of these
packages, add it to `requirements.txt` as `name==version`.

Every package pinned in `requirements.txt` is installed, whether or not
anything uses it.

The report says what to add. For example:

```text
rich is installed but not in requirements.txt. Add rich==13.7.0 and
freeze again.
```

```text
numpy 2.4.2 is newer than the image's 2.3.1, and analysis.ipynb imports
it. Add numpy==2.4.2 to requirements.txt and freeze again.
```

### Warnings

Some differences only warn. The freeze still goes ahead:

- a pinned version differs from the one installed in your environment
- a pinned package is not installed in your environment

For example:

```text
pandas: requirements.txt pins 2.3.1, but this environment has 3.0.1.
The image will have 2.3.1.
```

Warnings show in the freeze report, in `icos-freeze.json` under
`requirements_warnings`, and in the package's `HOW_TO_RUN.md`. If a
result does not reproduce, look there first. Packages that are installed
but not used are recorded in `icos-freeze.json` under
`unused_installed`.

### Other dependency files

Other files such as `environment.yml` or `requirements-dev.txt` are
still found, listed and packaged. They do not decide what gets
installed. Only `requirements.txt` does.

## Install cells stop a freeze

Freeze refuses to run when a notebook installs packages from inside a
cell. This is the most common reason a freeze is blocked.

A cell line is caught when it starts with `!` or `%`, then `pip`, `pip3`,
`conda` or `mamba`, then `install`. For example:

```text
!pip install pandas
%conda install xarray
```

A package installed from inside a notebook is invisible to anyone
rebuilding the environment. The image and the requirement files no longer
describe what the notebook needs, so a rebuild would produce something
that cannot run your work.

The fix is to move those packages into `requirements.txt` beside your
notebooks, as exact `name==version` pins, install them into your
environment, and freeze again.

Before, in a notebook cell:

```text
!pip install pandas==2.2.2
```

After, in `requirements.txt`:

```text
pandas==2.2.2
```

Be aware of what the check does not see. It reads the text of your
notebooks and nothing else. An install hidden behind `subprocess`, one
written as `!python -m pip install`, or a command assembled in a variable
all slip past it, and it does not care whether the cell was ever run.
Those installs still break a rebuild. They are simply not caught.

The report lists one line per notebook, naming the packages to move.
Only ticked notebooks are checked. Unticking a notebook takes it out of
the package as well.

## Other reasons a freeze is refused

A version conflict stops a freeze: a notebook pins a package to one exact
version and a dependency file in the same directory pins it to another.
The report shows each conflict with a button per version, so you can see
the exact edit that settles it.

A server that does not report which image it is running also stops a
freeze. Without the base image there is nothing to build on. If you see
this on the ICOS hub, report it.

## What you get

The package is a zip with this layout, where `<name>` is the package
name (see [The package name](#the-package-name)):

```text
.dockerignore
HOW_TO_RUN.md
docker-compose.yml
icos-freeze.json
build.<name>/Dockerfile
content/
```

- `content/`: the files you ticked, subfolders kept. Notebooks have
  their outputs cleared unless you unticked that option (see
  [Notebook outputs](#notebook-outputs)).
- `build.<name>/Dockerfile`: rebuilds the image. It is built from the
  top of the package, not from inside `build.<name>/`.
- `docker-compose.yml`: builds and runs it with one command.
- `.dockerignore`: keeps editor leftovers out of the build.
- `icos-freeze.json`: what was frozen, and from which image.
- `HOW_TO_RUN.md`: build instructions for the package.

The layout matches the ICOS components repository. To add the package
there, copy `build.<name>/` and `content/` into a folder called
`<name>/` in that repository.

### The Dockerfile

The Dockerfile is short:

- `ARG BASE=` names the image your JupyterLab runs on, and a
  `# Digest:` comment records its exact digest when it is known.
- `FROM $BASE` starts from that image.
- When `requirements.txt` pins anything, it is copied in and
  installed, with uv if the image has it and pip otherwise. The image
  then records its own package list again, so a session started from
  it can be frozen in turn.
- Last, everything in `content/` is copied to `/home/jovyan`, the
  home folder inside the container.

Only `content/` goes into the image. The rest of the package says how
the image is built, or records what was frozen, so it means nothing to
anything running inside it.

## Where freeze writes

Freeze leaves your own files alone, and opening the report writes
nothing. When you download a package, everything it makes goes into a
hidden folder, `.icos-freeze/`, inside the directory you froze. That
folder has the same layout as the zip, plus every zip you download, so
you can use one again later without freezing a second time.
Downloading again under the same name replaces that zip.

Each download refreshes the folder. A file you no longer tick, or have
deleted from your directory, is removed from `content/` too. Saved zips
are kept.

The file browser does not list folders whose names start with a dot,
so your directory looks unchanged. To see the folder, open a terminal
in that directory and run `ls -a`. JupyterLab also has View > Show
Hidden Files, but that item only appears when the server allows hidden
files.

## The package name

Step 3 is the last part of the report. The Package name field and the
Download package button share one row. The field starts empty, and you
make the name up. Type it, then select Download package. Pressing Enter
in the name field does the same.

The name becomes both the zip name, `<name>.zip`, and the Docker image
tag, `icos-frozen:<name>`, used in the package's compose file and
`HOW_TO_RUN.md`.

Because it is an image tag, the name is cleaned up: capitals become
lowercase, anything other than letters, digits and underscores becomes
`_`, and it is cut to 64 characters. `My Run 2` becomes `my_run_2`.

Neither the zip nor the tag carries a date or time. To keep two builds
apart, give them different names.

The Download package button stays disabled until the package can be
made, and a line under it says why. When a red problem blocks the
freeze, the line points you to step 2, where the problem itself is
listed. Otherwise it says the report is still updating after a change,
or "Type a name to enable the download".

After a download, a note below the button confirms the zip was
downloaded and, when the copy was saved, that one is also in the
folder's `.icos-freeze/`.

The Close button sits below step 3. It only closes the report
window and does not download anything.

## Notebook outputs

Above the name field, step 3 has a checkbox, Clear notebook outputs in
the package. It starts ticked and is remembered for each folder, like
the file ticks. Your own notebooks are not changed.

When it is ticked, the notebook copies in `.icos-freeze/` and in the
zip are cleaned the way the components repository cleans them, with
`nbstripout` and its extra keys:

- outputs and run counters of code cells are cleared
- cell ids are renumbered from 0
- notebook metadata `signature`, `widgets` and `toc` is removed
- cell metadata `collapsed`, `ExecuteTime`, `execution`,
  `heading_collapsed`, `hidden`, `scrolled`, `editable`, `slideshow`
  and `tags` is removed

Code and markdown stay. A notebook that cannot be read, or is over
100 MB, is copied unchanged.

Clearing makes the package smaller, keeps tokens, paths and data
previews in outputs from leaking, and means a rebuilt package has to
produce its results from scratch. Untick it when the package should keep
your results so they can be compared later.

`icos-freeze.json` records the choice in `outputs_cleared` and lists
the notebooks that could not be cleared in `outputs_not_cleared`.
`HOW_TO_RUN.md` says in one line which it was: the outputs were
cleared, so the notebooks show no results until they are run, or they
were kept for comparison.

## What happens next

The steps below are where Freeze is going. They are not built yet:
today, Freeze ends with the downloaded package.

Once you are sure of the package, you will add information about where
the work comes from. Freezing will then let ICOS know that the package
is ready to receive a PID, and ICOS assigns it. See
[What happens next](index.md#what-happens-next) on the home page.
