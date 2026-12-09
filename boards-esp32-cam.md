# AI-Thinker ESP32-CAM

Validated base package, revision `2026.0.1`. Publication approved for the development channel on 2026-12-09.

## Purpose and requirements

Configures the tested MCU base. Add shared settings, Wi-Fi and web packages in the device YAML. Use ESPHome `2026.12.0b2`; compatibility with older releases has not been established for this publication. Unused expansion buses and LEDs are deliberately absent. Peripheral tests follow in the projects that use them.

## Configuration

```yaml
packages:
  board: !include boards/esp32/cam.yaml
  settings: !include common/core/settings.yaml
  wifi_base: !include common/network/wifi.yaml
  wifi_dynamic: !include common/network/wifi_dynamicip.yaml
  webserver: !include common/network/webserver.yaml
```

Provide the standard `device_internal_name`, `device_wifi_name`, `device_friendly_name` and `device_sampling_time` substitutions and the secret bindings required by the shared packages. Paths above assume the device YAML is at the framework root.

## GPIO mappings

| Function | GPIO | Notes |
| --- | --- | --- |
| Camera XCLK | 0 | Boot strap; 20 MHz |
| Flash LED | 4 | Manual control; SD disabled |
| Camera data D0 | 5 | Camera bus |
| Camera data D1 | 18 | Camera bus |
| Camera data D2 | 19 | Camera bus |
| Camera data D3 | 21 | Camera bus |
| Pixel clock | 22 | Camera bus |
| HREF | 23 | Camera bus |
| VSYNC | 25 | Camera bus |
| Control SDA | 26 | Dedicated camera I2C |
| Control SCL | 27 | Dedicated camera I2C |
| Power down | 32 | Camera control |
| Camera data D6 | 34 | Camera bus |
| Camera data D7 | 35 | Camera bus |
| Camera data D4 | 36 | Camera bus |
| Camera data D5 | 39 | Camera bus |

## Firmware and runtime settings

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| Board | `board` | `esp32cam` | Configured | Firmware selection | See YAML |
| Board | `variant` | `esp32` | Configured | Firmware selection | See YAML |
| Board | `flash_size` | `4MB` | Configured | Firmware selection | See YAML |
| Board | `mode` | `quad` | Configured | Firmware selection | See YAML |
| Board | `speed` | `40MHz` | Configured | Firmware selection | See YAML |
| Board | `resolution` | `800x600` | Configured | Firmware selection | See YAML |
| Board | `jpeg_quality` | `10` | Configured | Firmware selection | See YAML |
| Board | `max_framerate` | `5 fps` | Configured | Firmware selection | See YAML |

The table describes build settings, not detected component capacities.

## Behaviour and validation

Physical boot/Wi-Fi/web base passed on ESPHome `2026.12.0b2`, tested by Pascal on 2026-12-09. Configuration acceptance, compiler evidence and physical results are separate: installed firmware and runtime logs establish the physical result; compiler transcripts were not supplied for every later-added board. The original nine-board batch has complete isolated compiler evidence.

Camera initialization, manual flashlight, three decoded 800×600 JPEG snapshots and a 15-second encrypted API stream passed. The stream delivered 23 frames, about 1.5 fps; 5 fps is the configured maximum, not a measured guarantee. 8192 KB PSRAM was detected. Intermittently rejected temperature readings remain an open diagnostic follow-up. Image calibration, pixel-perfect orientation and endurance are untested.

This base pass does not validate added peripherals, an unreported API client handshake, OTA operation, electrical suitability of external wiring or long-term reliability.

## Earlier evidence

The preceding private development revision had no broader current hardware approval.

Earlier header entries retain their original scope; they do not prove peripheral operation in this base configuration.

## References

- [ESPHome platform documentation](https://esphome.io/components/esp32/).
