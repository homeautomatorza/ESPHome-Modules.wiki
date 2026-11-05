# FireBeetle 2 ESP32-P4 AI Vision Hosted C6 F16/P32 Boilerplate Device File

A complete device configuration for FireBeetle 2 ESP32-P4 AI Vision Hosted C6 F16/P32 Boilerplate Device File. It combines the packages listed below with any recipe-specific settings.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/recipes/boilerplates/esphome_p4_f16p32_firebeetle_2_ai_vision_c6_boilerplate.yaml)

## What it provides


Named entities or controls in this file:

- Audio Diagnostic

Configured sections: `substitutions`, `packages`, `esphome`, `web_server`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_friendly_name` | `ESPHome FireBeetle 2 ESP32-P4 AI Vision C6` |
| `device_internal_name` | `esphome_firebeetle_2_esp32_p4_c6` |
| `device_sampling_time` | `30s` |
| `device_wifi_name` | `haza-p4-c6-boilerplate` |

## Use this recipe

Use the YAML from its existing recipe folder so relative package paths resolve. If you copy it elsewhere, adapt those paths and retain the required secret bindings.

## Included packages

- [boards/esp32/p4_firebeetle_2_ai_vision.yaml](boards-esp32-p4_firebeetle_2_ai_vision)
- [common/core/settings.yaml](common-core-settings)
- [common/time/home_assistant.yaml](common-time-home_assistant)
- [common/network/wifi.yaml](common-network-wifi)
- [common/network/wifi_dynamicip.yaml](common-network-wifi_dynamicip)
- [common/network/webserver.yaml](common-network-webserver)

## Behaviour and setup notes

- Public boilerplates use dynamic IP addressing.
- Bluetooth is deliberately excluded from this boilerplate for now. The current ESP-Hosted BLE path rendered web entities but failed runtime validation on this board.
- MIPI CSI and MIPI DSI are not exposed yet.

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.3
- Recommended ESPHome: 2026.8 beta or newer
- Config validated: ESPHome 2026.7.3 local CLI, 2026-08-24
- Compile validated: ESPHome 2026.7.3 local CLI, 2026-08-24
- Hardware validated: ESPHome 2026.8.0 serial upload, serial log, and web checks for P4 core, PSRAM, hosted C6 Wi-Fi/network stack, and onboard PDM microphone, 2026-08-24
- Validation status: Beta hardware-validated for core/network/audio bring-up. Bluetooth is excluded until hosted C6 BLE runtime support is stable on this board.

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [wiki.dfrobot.com — reference](https://wiki.dfrobot.com/dfr1172/)
- [www.dfrobot.com — product-2915.html](https://www.dfrobot.com/product-2915.html)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — esp32_hosted.html](https://esphome.io/components/esp32_hosted.html)

[Module catalogue](module-catalogue)
