# Framework Overview

HAZA keeps reusable configuration separate from complete devices. A device file
assembles only the packages needed for that build.

## Public Layout

| Path | Role |
|---|---|
| `boards/` | Board platform, memory, pins, buses, LEDs, and hardware defaults |
| `common/` | Shared core, network, display, and time packages |
| `peripherals/` | Reusable display and other peripheral packages |
| `sensors/` | Reusable sensor packages grouped by interface |
| `recipes/boilerplates/` | Clean device starting points |
| `recipes/samples/` | Focused examples that demonstrate one idea |
| `recipes/projects/` | Complete cookbook builds and their evidence |
| `wiki/` | Editable source for this hosted wiki |

## Package Layers

A typical device starts with substitutions, then includes a board package,
shared settings, networking, time, and the sensors needed by the project.

```yaml
substitutions:
  device_internal_name: example_room_sensor
  device_wifi_name: example-room-sensor
  device_friendly_name: Example Room Sensor
  device_sampling_time: 30s

packages:
  board: !include boards/esp32/c3_super_mini.yaml
  settings: !include common/core/settings.yaml
  wifi: !include common/network/wifi.yaml
  time: !include common/time/home_assistant.yaml
```

This is an assembly pattern, not a universal include list. Read each package
header because a board may already define a bus or LED, and another package may
need variables that are not shown here.

## Why Projects Keep Their Own Evidence

A reusable sensor can pass a config check in an isolated test configuration and
still fail because of power, wiring, address, placement, or a damaged module.
Cookbook projects keep
their own validation notes so the combined device has end-to-end evidence rather
than inheriting assumptions from individual files.

See [Module Catalogue](module-catalogue) for the current package groups and
[Validation](validation) for the status language.
