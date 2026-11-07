# Room Sense Plus Project

A complete device configuration for Room Sense Plus Project. It combines the packages listed below with any recipe-specific settings.

**Documentation status:** C3/ENS160 approved and frozen by Pascal on 2026-11-07. The C6/SGP30 alternate is outside this approval.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/main/recipes/projects/room_sense/plus/esphome_room_sense_plus_project.yaml)

## What it provides

- room temperature and humidity
- room illuminance
- ENS160 eCO2, TVOC, and air quality readings
- standard WiFi, API, OTA, web server, uptime, status, and diagnostic entities from the shared framework packages

Configured sections: `substitutions`, `packages`, `esphome`, `status_led`, `uart`, `spi`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_friendly_name` | `Room Sense Plus` |
| `device_internal_name` | `haza_room_sense_plus` |
| `device_sampling_time` | `30s` |
| `device_wifi_name` | `haza-room-sense-plus` |
| `github_url` | `https://github.com/homeautomatorza/ESPHome-Modules` |
| `github_ref` | `79c989b279b55249b76417bd184105343a8d5798` |
| `github_refresh` | `1d` |

## Use this recipe

Copy the C3/ENS160 YAML into your ESPHome configuration folder and supply the required secret bindings locally. Its shared packages are pinned to public revision `79c989b279b55249b76417bd184105343a8d5798`, verified against the tested production package cache. Keep that pin unchanged for this frozen release.

## Included packages

- [boards/esp32/c3_super_mini.yaml](boards-esp32-c3_super_mini)
- [common/core/settings.yaml](common-core-settings)
- [common/time/home_assistant.yaml](common-time-home_assistant)
- [common/network/wifi.yaml](common-network-wifi)
- [common/network/wifi_dynamicip.yaml](common-network-wifi_dynamicip)
- [common/network/webserver.yaml](common-network-webserver)
- [sensors/i2c/bh1750.yaml](sensors-i2c-bh1750)
- [sensors/i2c/aht2x_3x.yaml](sensors-i2c-aht2x_3x)
- [sensors/i2c/ens160.yaml](sensors-i2c-ens160)

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: C3/ENS160 production update passed OTA, startup-log review, ESPHome web and Home Assistant checks on 2026-11-07 with ESPHome 2026.10.1.
- Final frozen recipe configuration: passed on ESPHome 2026.10.0 on 2026-11-07. No new compile was performed during the release review.
- Validation status: ENS160 recipe passed compile, OTA upload, and web visual confirmation

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — reference](https://esphome.io/)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — bh1750.html](https://esphome.io/components/sensor/bh1750.html)
- [esphome.io — aht10.html](https://esphome.io/components/sensor/aht10.html)
- [esphome.io — ens160.html](https://esphome.io/components/sensor/ens160.html)

[Module catalogue](module-catalogue)

<!-- Recipe guide links -->
[Full project guide](recipes-projects-room_sense-plus-README) · [Validation](recipes-projects-room_sense-plus-documents-validation) · [Troubleshooting](recipes-projects-room_sense-plus-documents-troubleshooting) · [Changelog](recipes-projects-room_sense-plus-documents-changelog)
<!-- End recipe guide links -->
