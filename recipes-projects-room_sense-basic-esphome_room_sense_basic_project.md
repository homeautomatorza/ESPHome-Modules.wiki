# HAZA Room Sense Basic Project

A complete device configuration for HAZA Room Sense Basic Project. It combines the packages listed below with any recipe-specific settings.

**Documentation status:** Approved by Pascal on 2026-11-04. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/recipes/projects/room_sense/basic/esphome_room_sense_basic_project.yaml)

## What it provides

- room temperature and humidity
- room illuminance
- standard WiFi, API, OTA, web server, uptime, status, and diagnostic entities from the shared framework packages

Configured sections: `substitutions`, `packages`, `esphome`, `status_led`, `uart`, `spi`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_friendly_name` | `HAZA Room Sense Basic` |
| `device_internal_name` | `haza_room_sense_basic` |
| `device_sampling_time` | `30s` |
| `device_wifi_name` | `haza-room-sense-basic` |

## Use this recipe

Use the YAML from its existing recipe folder so relative package paths resolve. If you copy it elsewhere, adapt those paths and retain the required secret bindings.

## Included packages

- [boards/esp32/c3_super_mini.yaml](boards-esp32-c3_super_mini)
- [common/core/settings.yaml](common-core-settings)
- [common/time/home_assistant.yaml](common-time-home_assistant)
- [common/network/wifi.yaml](common-network-wifi)
- [common/network/wifi_dynamicip.yaml](common-network-wifi_dynamicip)
- [common/network/webserver.yaml](common-network-webserver)
- [sensors/i2c/bh1750.yaml](sensors-i2c-bh1750)
- [sensors/i2c/aht2x_3x.yaml](sensors-i2c-aht2x_3x)

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Basic validation device, 2026-08-02
- Validation status: Hardware validated; documentation approved by Pascal, 2026-11-04

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — reference](https://esphome.io/)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — bh1750.html](https://esphome.io/components/sensor/bh1750.html)
- [esphome.io — aht10.html](https://esphome.io/components/sensor/aht10.html)

[Module catalogue](module-catalogue)

<!-- Recipe guide links -->
[Full project guide](recipes-projects-room_sense-basic-README) · [Validation](recipes-projects-room_sense-basic-documents-validation) · [Troubleshooting](recipes-projects-room_sense-basic-documents-troubleshooting) · [Changelog](recipes-projects-room_sense-basic-documents-changelog)
<!-- End recipe guide links -->
