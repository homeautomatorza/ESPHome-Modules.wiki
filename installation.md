# Installation

There are three practical ways to work with the framework. A local copy is the
easiest choice while learning because package paths and updates stay visible.

## ZIP

1. Download the repository ZIP from the
   [public repository](https://github.com/homeautomatorza/ESPHome-Modules).
2. Extract it on the computer or host where you manage ESPHome files.
3. Keep the `boards/`, `common/`, `peripherals/`, and `sensors/` folders beside
   any boilerplate or device file that uses their relative paths.
4. Copy `sample_secrets.yaml` to your own secrets file and replace placeholders
   locally. Never commit the populated file.
5. Choose a boilerplate or project and run a config check before compiling.

ZIP downloads do not update themselves. Download a newer copy when you choose
to adopt framework changes.

## Clone

Clone the repository when you want Git history and controlled updates:

```bash
git clone https://github.com/homeautomatorza/ESPHome-Modules.git
cd ESPHome-Modules
```

The default branch is the stable public snapshot. The `dev` branch contains the
latest reviewed development work but may change more often:

```bash
git switch dev
```

Before pulling an update, review the [Changelog](changelog) and keep a copy of
your own device files. Do not overwrite local secrets or project-specific
changes.

## Remote Packages

ESPHome can fetch package files from Git. This is useful once you understand the
package dependencies and want updates to be deliberate.

```yaml
packages:
  haza_framework:
    url: https://github.com/homeautomatorza/ESPHome-Modules
    ref: main
    files:
      - common/core/settings.yaml
      - common/network/wifi.yaml
    refresh: 1d
```

Use only files that belong together, and provide every substitution or secret
they require. Pin `ref` to a tag or commit when repeatable builds matter. A
branch reference can change the next time ESPHome refreshes it.

Remote packages do not remove the need to inspect the YAML. Board packages and
some sensors expect supporting buses, substitutions, or companion packages.

## First Check

Whichever method you choose:

1. Match the package to the exact board and hardware.
2. Read the YAML header and required variables.
3. Add local secrets without publishing them.
4. Run `esphome config <device>.yaml`.
5. Run `esphome compile <device>.yaml`.
6. Follow [First Firmware Upload](first-firmware-upload) for the initial USB
   installation, then inspect the logs before calling the build hardware
   validated.

For a tour of the dashboard, editor, install methods, job queue, and logs, see
[Finding Your Way Around ESPHome](esphome-ui-primer).

For a ready-made starting file, continue with the
[Boilerplate Quick Start](boilerplate-quick-start).
