# HAZA Room Sense Air Project - C6 Air Sensor Bring-Up

A complete device configuration for HAZA Room Sense Air Project - C6 Air Sensor Bring-Up. It combines the packages listed below with any recipe-specific settings.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/recipes/projects/room_sense/air/esphome_room_sense_air_project.yaml)

Configured sections: `substitutions`, `packages`, `esphome`, `status_led`, `uart`, `spi`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_friendly_name` | `HAZA Room Sense Air` |
| `device_internal_name` | `haza_room_sense_air` |
| `device_sampling_time` | `30s` |
| `device_wifi_name` | `haza-room-sense-air` |

## Use this recipe

Use the YAML from its existing recipe folder so relative package paths resolve. If you copy it elsewhere, adapt those paths and retain the required secret bindings.

## Included packages

- [boards/esp32/c6_super_mini.yaml](boards-esp32-c6_super_mini)
- [common/core/settings.yaml](common-core-settings)
- [common/time/home_assistant.yaml](common-time-home_assistant)
- [common/network/wifi.yaml](common-network-wifi)
- [common/network/wifi_dynamicip.yaml](common-network-wifi_dynamicip)
- [common/network/webserver.yaml](common-network-webserver)
- [sensors/i2c/bh1750.yaml](sensors-i2c-bh1750)
- [sensors/i2c/bme280.yaml](sensors-i2c-bme280)
- [sensors/i2c/sgp30.yaml](sensors-i2c-sgp30)
- [sensors/i2c/sps30.yaml](sensors-i2c-sps30)

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.0
- Recommended ESPHome: 2026.7.4 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Stage 3 validated on validation hardware, 2026-08-17
- Validation status: Stage 3 SPS30 compile, OTA, log, and web checks passed

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — reference](https://esphome.io/)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — bh1750.html](https://esphome.io/components/sensor/bh1750.html)
- [esphome.io — bme280.html](https://esphome.io/components/sensor/bme280.html)
- [esphome.io — sgp30.html](https://esphome.io/components/sensor/sgp30.html)
- [esphome.io — sps30.html](https://esphome.io/components/sensor/sps30.html)

[Module catalogue](module-catalogue)

<!-- Recipe guide links -->
[Full project guide](recipes-projects-room_sense-air-README) · [Validation](recipes-projects-room_sense-air-documents-validation) · [Troubleshooting](recipes-projects-room_sense-air-documents-troubleshooting) · [Changelog](recipes-projects-room_sense-air-documents-changelog)
<!-- End recipe guide links -->
