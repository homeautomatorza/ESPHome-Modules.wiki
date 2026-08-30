# System Requirements

The exact requirements depend on the board and project, but every HAZA build
needs a working ESPHome environment and a way to make the first physical
connection to the device.

## Minimum

- ESPHome installed and able to run a config check
- a board supported by ESPHome and matched to the correct package
- a YAML-aware text editor
- a USB data cable or another flashing method supported by the board
- the substitutions and secrets required by the selected packages
- the sensors, peripherals, wiring, and power supply required by the project

The public framework currently targets ESPHome 2026-era releases. Each YAML
header records its own minimum and recommended version, which may be newer than
the general framework baseline.

## Recommended Workstation Setup

- Git for cloning and updating the repository
- Visual Studio Code or another editor with YAML support
- access to ESPHome logs
- a digital multimeter for checking power, continuity, and wiring
- Home Assistant when the selected packages use its API, time source, or
  entities

See [Recommended Starter Hardware](recommended-starter-hardware) and
[Recommended Starter Tools](recommended-starter-tools) for a practical first
bench setup.

## Secrets And Names

Packages may expect values such as Wi-Fi credentials, API encryption keys,
fallback access-point passwords, static network details, or device-name
substitutions. Read the selected YAML headers before compiling.

Never publish your real secrets file, API key, password, private hostname, or
unredacted logs.

## Hardware Notes

Similar-looking ESP32 variants do not share every pin, peripheral, flash size,
or PSRAM layout. Match the exact board model and memory layout. Check voltage
levels before connecting a sensor, and do not place mains voltage on a
solderless breadboard.

Automated validation confirms YAML or firmware build behaviour only. Read
[Validation](validation) for the evidence levels used by this project.
