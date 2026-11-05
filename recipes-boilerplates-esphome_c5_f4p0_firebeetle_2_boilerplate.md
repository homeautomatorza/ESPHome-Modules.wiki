# FireBeetle 2 ESP32-C5 F4/P0 Boilerplate Device File

A complete device configuration for FireBeetle 2 ESP32-C5 F4/P0 Boilerplate Device File. It combines the packages listed below with any recipe-specific settings.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/recipes/boilerplates/esphome_c5_f4p0_firebeetle_2_boilerplate.yaml)

Configured sections: `substitutions`, `packages`, `esphome`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_friendly_name` | `ESPHome FireBeetle 2 ESP32-C5 F4 P0` |
| `device_internal_name` | `esphome_firebeetle_2_esp32_c5` |
| `device_sampling_time` | `30s` |
| `device_wifi_name` | `esphome-firebeetle-2-esp32-c5` |

## Use this recipe

Use the YAML from its existing recipe folder so relative package paths resolve. If you copy it elsewhere, adapt those paths and retain the required secret bindings.

## Included packages

- [boards/esp32/c5_firebeetle_2.yaml](boards-esp32-c5_firebeetle_2)
- [common/core/settings.yaml](common-core-settings)
- [common/time/home_assistant.yaml](common-time-home_assistant)
- [common/network/wifi.yaml](common-network-wifi)
- [common/network/wifi_dynamicip.yaml](common-network-wifi_dynamicip)
- [common/network/webserver.yaml](common-network-webserver)

## Behaviour and setup notes

- Public boilerplates use dynamic IP addressing.
- The board status LED shares GPIO15 with the DFRobot GDI LCD backlight. Remove the status LED if a project uses that backlight.

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.3
- Recommended ESPHome: 2026.8 beta or newer
- Config validated: ESPHome 2026.7.3 and 2026.8.0
- Compile validated: ESPHome 2026.7.3 and 2026.8.0
- Hardware validated: Bare-board bring-up, 2026-08-24
- Validation status: Passed compile, serial upload, log check, and web check on a physical FireBeetle 2 ESP32-C5 with no external peripherals attached.

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [wiki.dfrobot.com — reference](https://wiki.dfrobot.com/dfr1222/)
- [www.dfrobot.com — product-2976.html](https://www.dfrobot.com/product-2976.html)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)

[Module catalogue](module-catalogue)
