# C3 Mini OLED

Validated base package, revision `2026.0.1`. Publication approved for the development channel on 2026-12-09.

## Purpose and requirements

Configures the tested MCU base. Add shared settings, Wi-Fi and web packages in the device YAML. Use ESPHome `2026.12.0b2`; compatibility with older releases has not been established for this publication. Unused expansion buses and LEDs are deliberately absent. Peripheral tests follow in the projects that use them.

## Configuration

```yaml
packages:
  board: !include boards/esp32/c3_oled_0_42_display.yaml
  settings: !include common/core/settings.yaml
  wifi_base: !include common/network/wifi.yaml
  wifi_dynamic: !include common/network/wifi_dynamicip.yaml
  webserver: !include common/network/webserver.yaml
```

Provide the standard `device_internal_name`, `device_wifi_name`, `device_friendly_name` and `device_sampling_time` substitutions and the secret bindings required by the shared packages. Paths above assume the device YAML is at the framework root.

## GPIO mappings

| Function | GPIO | Notes |
| --- | --- | --- |
| OLED SDA | 5 | Onboard OLED control |
| OLED SCL | 6 | Onboard OLED control |

## Firmware and runtime settings

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| Board | `board` | `esp32-c3-devkitm-1` | Configured | Firmware selection | See YAML |
| Board | `variant` | `esp32c3` | Configured | Firmware selection | See YAML |
| Board | `flash_size` | `4MB` | Configured | Firmware selection | See YAML |

The table describes build settings, not detected component capacities.

## Behaviour and validation

Physical boot/Wi-Fi/web base passed on ESPHome `2026.12.0b2`, tested by Pascal on 2026-12-09. Configuration acceptance, compiler evidence and physical results are separate: installed firmware and runtime logs establish the physical result; compiler transcripts were not supplied for every later-added board. The original nine-board batch has complete isolated compiler evidence.

The onboard SSD1306 72×40 display at 0x3C passed the visible cycling-pattern test using the separate [OLED package](peripherals-display-ssd1306_0_42_oled_i2c). Display operations of 76–83 ms were logged at 50 kHz; performance tuning was not tested.

This base pass does not validate added peripherals, an unreported API client handshake, OTA operation, electrical suitability of external wiring or long-term reliability.

## Earlier evidence

- - Minimum ESPHome: Not established
- - Recommended ESPHome: Not established; select a version after
- - Config validated: Not recorded for this revision
- - Compile validated: Not recorded for this revision
- - Hardware validated: Not validated for the current package

Earlier header entries retain their original scope; they do not prove peripheral operation in this base configuration.

## References

- [ESPHome platform documentation](https://esphome.io/components/esp32/).
