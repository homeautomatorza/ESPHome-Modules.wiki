# Boilerplate Quick Start

Use a boilerplate when you want a clean ESPHome device file for a supported
board before adding sensors, peripherals, naming, and automations.

## Before You Start

- Check the [System Requirements](system-requirements).
- Read the [Installation](installation) page.
- Identify the exact board model, flash size, and PSRAM size.
- Keep the framework folders in the same relative layout expected by the YAML.

## Basic Flow

1. Open the
   [boilerplates folder](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/recipes/boilerplates).
2. Choose the YAML file that matches the board and memory layout.
3. Copy it into the root of your ESPHome configuration layout.
4. Rename it for the device you are building.
5. Replace the example device names and review every substitution.
6. Provide the required local secrets.
7. Run an ESPHome config check.
8. Compile before adding extra hardware packages.

## Memory Labels

Boilerplate names use `F` for flash and `P` for PSRAM. For example, `F16P8`
means 16 MB flash and 8 MB PSRAM. `P0` means that the boilerplate does not
configure PSRAM.

Do not choose a larger memory profile merely because the YAML compiles. Match
the board you physically have.

## Add One Thing At A Time

Once the base file passes config and compile checks, add one sensor or
peripheral package and check again. This makes a bad path, missing variable,
pin conflict, or unsupported component much easier to isolate.

Boilerplates are starting points. Their individual headers record config,
compile, and hardware evidence for that revision.
