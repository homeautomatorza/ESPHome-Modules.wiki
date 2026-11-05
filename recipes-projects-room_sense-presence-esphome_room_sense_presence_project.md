# HAZA Room Sense Presence Project - C6 Presence Bring-Up

A complete device configuration for HAZA Room Sense Presence Project - C6 Presence Bring-Up. It combines the packages listed below with any recipe-specific settings.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/recipes/projects/room_sense/presence/esphome_room_sense_presence_project.yaml)

## What it provides


Named entities or controls in this file:

- Room Occupancy

Configured sections: `substitutions`, `packages`, `esphome`, `status_led`, `spi`, `uart`, `binary_sensor`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_friendly_name` | `HAZA Room Sense Presence` |
| `device_internal_name` | `haza_room_sense_presence` |
| `device_sampling_time` | `30s` |
| `device_wifi_name` | `haza-room-sense-presence` |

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
- [sensors/binary/hc_sr501.yaml](sensors-binary-hc_sr501)
- [sensors/uart/hlk_ld2410c_minimal.yaml](sensors-uart-hlk_ld2410c_minimal)

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `uart` | `tx_pin` | `GPIO3` |
| `uart` | `rx_pin` | `GPIO4` |
| `uart` | `baud_rate` | `256000` |
| `${device_internal_name}_occupancy` | `platform` | `template` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.0
- Recommended ESPHome: 2026.7.4 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3, 2026-08-17
- Hardware validated: Room Sense Presence validation device, 2026-08-17
- Validation status: Passed serial upload, log check, web check, and LD2410C presence-observed confirmation with ESPHome 2026.7.4

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — reference](https://esphome.io/)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — bh1750.html](https://esphome.io/components/sensor/bh1750.html)
- [esphome.io — bme280.html](https://esphome.io/components/sensor/bme280.html)
- [esphome.io — gpio.html](https://esphome.io/components/binary_sensor/gpio.html)
- [esphome.io — ld2410.html](https://esphome.io/components/sensor/ld2410.html)
- [esphome.io — uart.html](https://esphome.io/components/uart.html)

[Module catalogue](module-catalogue)

<!-- Recipe guide links -->
[Full project guide](recipes-projects-room_sense-presence-README) · [Validation](recipes-projects-room_sense-presence-documents-validation) · [Troubleshooting](recipes-projects-room_sense-presence-documents-troubleshooting) · [Changelog](recipes-projects-room_sense-presence-documents-changelog)
<!-- End recipe guide links -->
