# ESP8266 D1 Mini Pro

Validated base package, revision `2026.0.1`. Publication approved for the development channel on 2026-12-09.

## Purpose and requirements

Configures the tested MCU base. Add shared settings, Wi-Fi and web packages in the device YAML. Use ESPHome `2026.12.0b2`; compatibility with older releases has not been established for this publication. Unused expansion buses and LEDs are deliberately absent. Peripheral tests follow in the projects that use them.

## Configuration

```yaml
packages:
  board: !include boards/esp8266/d1_mini_pro.yaml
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
| Board | `board` | `d1_mini_pro` | Configured | Firmware selection | See YAML |

The table describes build settings, not detected component capacities.

## Behaviour and validation

Physical boot/Wi-Fi/web base passed on ESPHome `2026.12.0b2`, tested by Pascal on 2026-12-09. Configuration acceptance, compiler evidence and physical results are separate: installed firmware and runtime logs establish the physical result; compiler transcripts were not supplied for every later-added board. The original nine-board batch has complete isolated compiler evidence.

Board Model is published once after setup. Include the optional [chip-voltage diagnostic](common-core-esp8266_vcc) only with A0 unconnected. Voltage reporting passed; accuracy is unverified. UART0 is left to serial logging. No I2C, SPI or status LED is assigned by this public base. API encryption initialized; a client handshake remains untested.

This base pass does not validate added peripherals, an unreported API client handshake, OTA operation, electrical suitability of external wiring or long-term reliability.

## Earlier evidence

The preceding private development revision had no broader current hardware approval.

Earlier header entries retain their original scope; they do not prove peripheral operation in this base configuration.

## References

- [ESPHome platform documentation](https://esphome.io/components/esp8266/).
