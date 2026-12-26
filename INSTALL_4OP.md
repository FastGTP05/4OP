# Install 4OP on comma four

Target configuration: comma four, 2022 Ford Explorer Platinum, stock-supported
vehicle harness and factory driver assistance equipment. The driving controllers
and vehicle support are unchanged from comma.ai openpilot.

This is an **installable development build**, not a comma.ai release or a build
validated on your physical device. Desktop compilation, graphics checks, and unit
tests do not replace parked device checks or road validation.

Completed validation: Linux x86-64 minimal build (`scons --minimal`), six display
unit tests, Ruff lint, native rendering of radar/camera/stale/absent/RHD lead
panels at 536×240, and comma four main layout initialization. The installer was
downloaded back from the published URL and its SHA-256 matched `4op.json`.

## Install

Installer URL (enter this entire address on the comma):

```text
https://raw.githubusercontent.com/FastGTP05/4OP/installer/4op
```

1. Park the vehicle. Connect the comma to reliable power and Wi-Fi.
2. In stock openpilot, open **Settings → Software → uninstall openpilot**.
   This replaces the currently installed software. Save anything you need first.
3. On the setup screen, choose **custom software** and enter the URL above.
4. Let the installer download branch `4OP`, its submodules, and model/assets.
   It then starts the normal stock source build. Keep power and Wi-Fi connected;
   the first build can take substantially longer than a prebuilt installation.
5. Allow the normal AGNOS update/reboot if required. This source base requests
   AGNOS **20.8**. Do not interrupt an operating-system update.
6. While parked, verify the device starts without build errors, recognizes the
   Explorer, and shows normal camera feeds, calibration, and driver monitoring.
   A missing lead panel without a detected lead is expected. Complete any stock
   setup/calibration prompts before relying on the installation.

If setup/build fails, stop and retain the exact error. Return to stock using
`openpilot.comma.ai` in the device's installer. Device recovery instructions are
at https://comma.ai/setup. Do not attempt driving checks with a build/startup error.

## What the installer does

The installer starts with comma's official ARM64 nightly installer. The
reserved repository and branch string fields point to:

- Repository: `https://github.com/FastGTP05/4OP.git`
- Branch: `4OP`

Executable instructions are unchanged. `4op.json` on the `installer` branch records both
the official input and customized output SHA-256 hashes. The reproducible
preparation script is `tools/release/prepare_4op_installer.py`. The source branch
contains no precompiled vehicle-control changes. The installer follows the tip
of `4OP`, so subsequent source updates come from this repository.

The usual `installer.comma.ai/FastGTP05/4OP` shortcut targets the repository named
`openpilot`; it does **not** install this separate `4OP` repository.
