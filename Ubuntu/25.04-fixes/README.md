# Installing eSim 2.5 on Ubuntu 25.04: Dependency Issues and Fixes

**Author:** Rohit Kattimani

## Abstract

This report documents the process of installing eSim 2.5 on a clean Ubuntu 25.04
(Plucky Puffin) system, using both the packaged installer distributed at
[esim.fossee.in/downloads](https://esim.fossee.in/downloads) and the source on
the `installers` branch of the official eSim GitHub repository. Six distinct,
independently verified issues were found that prevent a successful installation
on Ubuntu 25.04. All six were diagnosed to their root cause and fixed, and the
eSim GUI, KiCad, NGHDL, and the SKY130 PDK were all confirmed to install and the
`esim` launcher confirmed to run afterward. Each issue is documented below with
the exact error text observed, the root cause, the fix applied, and evidence
that the fix worked, drawn directly from terminal logs captured during
installation.

## 1. Environment

- **Host virtualization:** Oracle VirtualBox
- **Guest OS:** Ubuntu 25.04 "Plucky Puffin" (`VERSION_ID="25.04"`, `VERSION_CODENAME=plucky`)
- **Python:** 3.13.3 (system default)
- **eSim package:** eSim-2.5, downloaded from esim.fossee.in/downloads
- **Reference source:** `FOSSEE/eSim`, `installers` branch, cloned from github.com/FOSSEE/eSim

All installation attempts were captured verbatim using the `script` command, so
that terminal output could be reproduced exactly rather than reconstructed from
memory:

```bash
script -c "./install-eSim.sh --install" ~/esim_install_log.txt
```

## 2. Methodology

The investigation proceeded iteratively. Each installation attempt was run to
the point of failure, the exact failing command and its output were extracted
from the captured log, the responsible script was located and read in full, a
root cause was identified, a fix was written and syntax checked with
`bash -n`, and the installer was re-run from the beginning to confirm the fix
worked and to surface the next issue. This continued until
`install-eSim.sh --install` completed with exit code 0 and the resulting
`esim` command was confirmed to actually launch the application, since an
installer can report success without every component being functional.

## 3. Summary of Findings

| # | Issue | Location | Severity | Fixed |
|---|-------|----------|----------|-------|
| 1 | Website-distributed eSim-2.5 installer has no dispatch case for Ubuntu 25.04 | `install-eSim.sh` (packaged zip) | Critical | Yes |
| 2 | `installers` branch dispatcher has a malformed `if` block, causing a bash syntax error | `Ubuntu/install-eSim.sh` | Critical | Yes |
| 3 | `installKicad` calls `exit 0` instead of `return 0`, silently terminating the whole installer with a false success code | `install-eSim-25.04.sh` | Critical | Yes |
| 4 | NGHDL's own installer script (bundled inside `nghdl.zip`) has no dispatch case for Ubuntu 25.04, and is independently re-extracted on every run, undoing any direct patch to the extracted copy | `nghdl/install-nghdl.sh` | High | Yes |
| 5 | `libcanberra-gtk-module` (GTK2) has been removed from Ubuntu's archives as of Plucky, breaking a combined `apt install` line | `install-nghdl-24.04.sh` | Medium | Yes |
| 6 | GHDL 4.1.0's `configure` script does not recognize LLVM 20, which is the default LLVM version on Ubuntu 25.04, causing the GHDL build to abort | `install-nghdl-24.04.sh` | High | Yes |

All six issues above were fixed and verified. The final installation completed
successfully end to end, including KiCad, NGHDL (GHDL and Verilator), the
SKY130 PDK, and the desktop launcher, and the `esim` command was confirmed to
be present and executable afterward.

## 4. Detailed Issues, Root Causes, and Fixes

### Issue 1: Packaged installer has no case for Ubuntu 25.04

**Severity: Critical**

**Observed error:**
```
Detected Ubuntu Version:
Unsupported Ubuntu version: 25.04 ()
```

**Root cause:** The `install-eSim.sh` script contained in the eSim-2.5 zip
downloaded from esim.fossee.in/downloads has a `case $VERSION_ID in ... esac`
block that only defines branches for `22.04`, `23.04`, and `24.04`. Any other
version falls through to the default branch, which prints an error and exits
immediately, before any dependency is installed. Separately, `FULL_VERSION`
was also found to be empty on this system, because it is derived with
`lsb_release -d | grep -oP '\d+\.\d+\.\d+'`, which requires a three-part
version number. Ubuntu 25.04's `lsb_release -d` reports only `Ubuntu 25.04`, a
two-part version, so the regular expression never matches.

Investigation of the `installers` branch on GitHub showed that this branch
already contains a working `"25.04")` case and a corresponding
`install-eSim-25.04.sh` script. The packaged download available on the eSim
website is therefore out of sync with the `installers` branch: the fix already
exists upstream, but has not been included in the distributed release archive.

**Fix applied:** The dispatcher script and the matching per-version script
were both replaced with the versions from the `installers` branch, restoring
25.04 support to the local working copy.

**Verification:** After swapping in the branch versions, running the installer
produced:
```
Detected Ubuntu Version:
Running script: .../install-eSim-scripts/install-eSim-25.04.sh --install
```
confirming the dispatcher now correctly routes to the 25.04-specific script.

---

### Issue 2: Malformed `if` block in the `installers` branch dispatcher

**Severity: Critical**

**Observed error:**
```
./install-eSim.sh: line 70: syntax error near unexpected token `}'
./install-eSim.sh: line 70: `}'
```

**Root cause:** In `Ubuntu/install-eSim.sh` on the `installers` branch, the
function `run_version_script` contains:
```bash
if [[ -f "$SCRIPT" ]]; then
    echo "Running script: $SCRIPT $ARGUMENT"
    bash "$SCRIPT" "$ARGUMENT"
echo "[eSim]" >> $config_dir/$config_file
    ...
}
```
The `if` block is never closed with `else`/`fi`. Execution falls directly into
what is clearly meant to be the body of a separate function,
`createConfigFile`, but the `function createConfigFile {` header line
preceding it is missing entirely. The stray closing brace that was meant to
end `createConfigFile` is therefore encountered while bash is still inside the
unclosed `if`, producing a syntax error. Since `run_version_script` is shared
code used for every supported Ubuntu version, this bug breaks the installer
entirely, for all versions, not only 25.04. A byte-for-byte `diff` between the
freshly cloned repository file and the copy used for testing confirmed the bug
is present in the upstream branch itself and was not introduced locally.

**Fix applied:** Replaced the malformed block with a correctly closed
`if/else/fi`, followed by the properly declared `createConfigFile` function
header:
```bash
if [[ -f "$SCRIPT" ]]; then
    echo "Running script: $SCRIPT $ARGUMENT"
    bash "$SCRIPT" "$ARGUMENT"
else
    echo "Installation script not found: $SCRIPT"
    exit 1
fi
}

function createConfigFile
{
    echo "[eSim]" >> $config_dir/$config_file
    ...
```

**Verification:** `bash -n install-eSim.sh` reported no syntax errors after
the fix, and the subsequent installer run proceeded past the dispatcher into
`installDependency` without error.

---

### Issue 3: `exit 0` inside `installKicad` silently aborts the entire installer

**Severity: Critical**

**Observed behavior:** An installer run completed with exit code 0 and printed
no error, yet afterward `which esim` returned nothing, the desktop launcher
did not exist, and the SKY130 PDK directory was missing. This was a false
positive: the script reported success while having silently skipped most of
the installation.

**Root cause:** Inside `installKicad` in `install-eSim-25.04.sh`:
```bash
if dpkg -s kicad &>/dev/null; then
    ...
    else
        echo "KiCad 8.0 is already installed."
        exit 0
    fi
fi
```
`exit 0` inside a bash function terminates the entire script, not just the
function. Because this branch is taken whenever KiCad 8.0 is already
installed, which is the normal case on any re-run or any system where a
previous attempt got that far, every subsequent step (`copyKicadLibrary`,
`installNghdl`, `installSky130Pdk`, `createDesktopStartScript`) is skipped,
and the script exits with status 0, which the top-level installer and any
calling automation would interpret as complete success.

**Fix applied:** Changed `exit 0` to `return 0`, so only the function returns
and the outer script continues:
```bash
else
    echo "KiCad 8.0 is already installed."
    return 0
fi
```

**Verification:** Confirmed via `which esim`, `ls ~/Desktop/esim.desktop`, and
`ls /usr/share/local/sky130_fd_pr` returning "No such file or directory"
before the fix, and all three existing and correct after a full run with the
fix applied.

---

### Issue 4: NGHDL's own installer lacks Ubuntu 25.04 support, and re-extraction from `nghdl.zip` overwrites any direct patch

**Severity: High**

**Observed error:**
```
Detected Ubuntu Version:
Unsupported Ubuntu version: 25.04 ()
```
This appeared after the main eSim GUI dependencies, KiCad, and KiCad library
setup had all completed successfully, at the point where `installNghdl` runs.

**Root cause:** `nghdl.zip`, which ships inside the eSim-2.5 release and is
unpacked by `installNghdl`, contains its own separate installer,
`nghdl/install-nghdl.sh`, with the identical version-detection and dispatch
pattern as the main installer. Its `install-nghdl-scripts` directory only
contains scripts for 22.04, 23.04, and 24.04, with no 25.04 case. Unlike the
main installer, this script and its per-version siblings are not present
anywhere in the `installers` branch of the eSim GitHub repository, meaning
there is no upstream fix to pull in for this component; `nghdl.zip` is
effectively a separately maintained sub-project bundled into the release. A
first attempt to patch the already-extracted `nghdl/install-nghdl.sh` directly
appeared to work in isolation, but was silently undone on the next full
installer run, because `installNghdl` always re-runs `unzip -o nghdl.zip`,
overwriting the extracted, patched file with the original unpatched one from
inside the archive.

**Fix applied:** The fix had to be made inside the archive itself, not the
extracted folder. `nghdl.zip` was extracted to a scratch location,
`install-nghdl.sh` was patched there to add a `"25.04")` case routing to the
existing `install-nghdl-24.04.sh` script (chosen because a later diff,
described in Issues 5 and 6, showed it uses an unpinned, more portable
LLVM/GHDL build approach than the 23.04 script), and the folder was re-zipped
and used to replace `nghdl.zip` in the working installer directory:
```bash
"24.04")
    SCRIPT="$SCRIPT_DIR/install-nghdl-24.04.sh"
    ;;
"25.04")
    echo "No dedicated NGHDL script for 25.04 yet, falling back to 24.04 script."
    SCRIPT="$SCRIPT_DIR/install-nghdl-24.04.sh"
    ;;
```

**Verification:** `unzip -l nghdl.zip` confirmed the patched
`install-nghdl.sh` was present at the expected path inside the new archive,
and a subsequent full run showed the dispatcher printing the fallback message
and correctly launching `install-nghdl-24.04.sh`.

---

### Issue 5: `libcanberra-gtk-module` has no installation candidate on Ubuntu 25.04

**Severity: Medium**

**Observed error:**
```
Package libcanberra-gtk-module is not available, but is referred to
by another package.
Error: Package 'libcanberra-gtk-module' has no installation candidate
```

**Root cause:** `install-nghdl-24.04.sh` installs two packages in a single
command:
```bash
sudo apt install -y libcanberra-gtk-module libcanberra-gtk3-module
```
`libcanberra-gtk-module`, the GTK2 sound-theming module, has been dropped
entirely from Ubuntu's archives as of Plucky; `apt-cache policy` confirmed no
candidate exists. `libcanberra-gtk3-module`, the GTK3 equivalent, is still
packaged and available. Because both packages are requested in one
`apt install` invocation, the single unresolvable package name causes the
entire command, and therefore the rest of the script, to fail.

**Fix applied:** Removed the obsolete GTK2 package name and kept only the
still-available GTK3 one:
```bash
sudo apt install -y libcanberra-gtk3-module
```

**Verification:** `apt-cache policy libcanberra-gtk-module
libcanberra-gtk3-module` showed no candidate for the former and a valid,
already-installed candidate for the latter. After the fix, the installer
proceeded past this line without error on the next run.

---

### Issue 6: GHDL 4.1.0 does not recognize LLVM 20, the default LLVM on Ubuntu 25.04

**Severity: High**

**Observed error:**
```
Configuring ghdl-4.1.0 build as per requirements
gcc (Ubuntu 14.2.0-19ubuntu2) 14.2.0
Build machine is: x86_64-linux-gnu
Unhandled version llvm 20.1.2

Error! Kindly resolve above error(s) and try again.
Aborting Installation...
```

**Root cause:** `install-nghdl-24.04.sh` installs the unversioned `llvm` and
`llvm-dev` packages, which on Ubuntu 25.04 resolve to LLVM 20.1.2, and then
runs `./configure --with-llvm-config=/usr/bin/llvm-config`. Inspection of
`ghdl-4.1.0/configure` showed an explicit version check:
```bash
check_version 12.0 $llvm_version ||
check_version 13.0 $llvm_version ||
...
check_version 18.1 $llvm_version ||
false; then
  echo "Debugging is enabled with llvm $llvm_version"
else
  echo "Unhandled version llvm $llvm_version"
```
GHDL 4.1.0's build system only recognizes LLVM versions up to 18.1. LLVM 20,
the version Ubuntu 25.04 installs by default, is not in this list, so the
build aborts. This is a genuine upstream compatibility gap between GHDL 4.1.0
and the LLVM version shipped by Ubuntu 25.04, rather than an error specific to
eSim's own scripting, though it is eSim's installer that surfaces it on this
platform.

**Fix applied:** Ubuntu 25.04 still provides the older, explicitly versioned
`llvm-18` and `llvm-18-dev` packages alongside the default `llvm`/`llvm-dev`,
confirmed via `apt list -a`. The script was patched to install
`llvm-18`/`llvm-18-dev` in addition to the existing packages, and to point
GHDL's `configure` at the versioned binary:
```bash
sudo apt install -y llvm-18 llvm-18-dev
...
./configure --with-llvm-config=/usr/bin/llvm-config-18
```

**Verification:** With this change, the full installer run proceeded through
the entire GHDL build, the Verilator build, and the NGHDL simulator build
without further errors, ending in:
```
NGHDL installed sucessfully
Installing SKY130 PDK......................
Copying SKY130 PDK.........................
-----------------eSim Installed Successfully-----------------
Type "esim" in Terminal to launch it
```
and the installer exited with status 0, this time genuinely, with every
component present.

## 5. Final Verification

After all six fixes were applied, the installer was re-run once more from a
state where none of the earlier partial installs interfered, and completed
the entire sequence end to end: dependency installation, KiCad, the eSim
KiCad library, NGHDL (GHDL and Verilator built from source against LLVM 18),
the SKY130 PDK, and the desktop launcher. The presence and correctness of the
final result was confirmed directly:

```bash
which esim
ls -la ~/Desktop/esim.desktop /usr/bin/esim /usr/share/local/sky130_fd_pr
esim
```

## 6. Limitations and Notes for Further Work

- The fix for Issue 4 through Issue 6 lives inside `nghdl.zip`, which is not
  tracked anywhere in the `installers` branch of the `FOSSEE/eSim` repository.
  This means the fix cannot be contributed as a plain script diff against that
  branch; it is included in this repository as a replacement archive
  (`nghdl-fixed-ubuntu25.04.zip`) alongside the two modified top-level
  scripts, with this document explaining exactly what changed inside it.
- The fix for Issue 6 works around GHDL 4.1.0's lack of LLVM 20 support by
  using LLVM 18 instead. It does not verify whether GHDL 4.1.0 behaves
  identically under LLVM 18 as it would under a version it fully supports for
  all VHDL constructs; broader functional testing of NGHDL designs was outside
  the scope of this task.
- Issue 1 points to a process gap rather than a code bug: the `installers`
  branch already contains 25.04 support that is not present in the release
  archive distributed from the eSim website. Keeping the distributed download
  in sync with the branch would prevent this specific issue from recurring
  for other users.
- Only the default `apt` mirror and package versions available at the time of
  testing (August 2026) were used. Package availability on Ubuntu's archives
  can change over time, so the specific package names and versions referenced
  here, such as `llvm-18`, should be re-verified if this report is used at a
  later date.

## 7. Files Changed

- `Ubuntu/install-eSim.sh`: fixed the malformed `if` block described in
  Issue 2.
- `Ubuntu/install-eSim-scripts/install-eSim-25.04.sh`: changed `exit 0` to
  `return 0` inside `installKicad`, described in Issue 3.
- `Ubuntu/25.04-fixes/nghdl-fixed-ubuntu25.04.zip`: replacement archive whose
  internal `install-nghdl.sh` adds a 25.04 dispatch case (Issue 4), and whose
  internal `install-nghdl-scripts/install-nghdl-24.04.sh` drops the obsolete
  `libcanberra-gtk-module` package (Issue 5) and installs and links against
  `llvm-18` instead of the default LLVM (Issue 6).

A compiled PDF version of this report, along with the LaTeX source, was
submitted by email by me, alongside this fork.
