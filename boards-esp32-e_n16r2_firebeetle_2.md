# FireBeetle 2 ESP32-E N16R2

Validated base package, revision `2026.0.1`. Publication approved for the development channel on 2026-12-09.

## Purpose and requirements

Configures the tested MCU base. Add shared settings, Wi-Fi and web packages in the device YAML. Use ESPHome `2026.12.0b2`; compatibility with older releases has not been established for this publication. Unused expansion buses and LEDs are deliberately absent. Peripheral tests follow in the projects that use them.

## Configuration

```yaml
packages:
  board: !include boards/esp32/e_n16r2_firebeetle_2.yaml
  settings: !include common/core/settings.yaml
  wifi_base: !include common/network/wifi.yaml
  wifi_dynamic: !include common/network/wifi_dynamicip.yaml
  webserver: !include common/network/webserver.yaml
```

Provide the standard `device_internal_name`, `device_wifi_name`, `device_friendly_name` and `device_sampling_time` substitutions and the secret bindings required by the shared packages. Paths above assume the device YAML is at the framework root.

## GPIO mappings

No GPIOs are assigned by this base package. Add peripherals explicitly in the device project.

## Firmware and runtime settings

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| Board | `board` | `esp32dev` | Configured | Firmware selection | See YAML |
| Board | `flash_size` | `16MB` | Configured | Firmware selection | See YAML |
| Board | `mode` | `quad` | Configured | Firmware selection | See YAML |
| Board | `speed` | `80MHz` | Configured | Firmware selection | See YAML |

The table describes build settings, not detected component capacities.

## Behaviour and validation

Physical boot/Wi-Fi/web base passed on ESPHome `2026.12.0b2`, tested by Pascal on 2026-12-09. Configuration acceptance, compiler evidence and physical results are separate: installed firmware and runtime logs establish the physical result; compiler transcripts were not supplied for every later-added board. The original nine-board batch has complete isolated compiler evidence.

2048 KB PSRAM detected; no memory stress test. Configured flash is 16 MB; the supplied boot excerpt does not independently establish flash capacity.

This base pass does not validate added peripherals, an unreported API client handshake, OTA operation, electrical suitability of external wiring or long-term reliability.

## Earlier evidence

- - Minimum ESPHome: 2026.6.0
- - Recommended ESPHome: 2026.7.3 or newer
- - Config validated: ESPHome 2026.7.3
- - Compile validated: ESPHome 2026.7.3
- - Hardware validated: Historical validation; current retest

Earlier header entries retain their original scope; they do not prove peripheral operation in this base configuration.

## References

- [ESPHome platform documentation](https://esphome.io/components/esp32/).
