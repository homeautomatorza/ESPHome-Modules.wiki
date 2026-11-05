# HAZA Weather Station Board v1

Provides the board configuration for the original HAZA weather-station hardware. It is not a general weather-station pin map.

**Documentation status:** Draft for review. Based on the current YAML and historical validation evidence retained below.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/boards/esp32/haza_weather_station_v1.yaml)

## What it provides

- ESP32 board/platform configuration
- status LED configuration
- I2C bus configuration
- sensor entities

Named entities or controls in this file:

- Internal Temperature
- Internal Temperature (F)

Configured sections: `esp32`, `status_led`, `i2c`, `sensor`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  board: !include boards/esp32/haza_weather_station_v1.yaml
```

## Hardware specifications

These specification notes were retained from the earlier package header. They require review against the exact fitted board; chip capabilities do not establish firmware support or physical validation.

- Not recorded; consult the board reference before wiring.

## Setup notes

These setup notes require review against the exact board revision. The runtime settings below show what the YAML actually configures.

- Dedicated package for the original HAZA weather station hardware.
- Uses the ESP32 DevKit style board and pin layout from the historical flat weather station configuration.
- This is not the Open Green Energy weather station board package.

## GPIO mappings

These are the package’s assignments. Check other included packages for conflicts; use the hardware references below for the physical board pinout.

| Function | GPIO | Notes |
| --- | --- | --- |
| Status LED | `GPIO2` | Active high. |
| I2C SDA | `GPIO21` | Configured by this package. |
| I2C SCL | `GPIO22` | Configured by this package. |

## Firmware and runtime settings

These settings come from the current YAML. **Configured** describes what the package selects; it does not establish physical validation.

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| `esp32` | Board profile | `esp32dev` | **configured** | Selects the build profile | Match the fitted hardware. |
| `esp32.framework` | Framework | `esp-idf` | **configured** | Selects the firmware framework | No framework version is pinned. |
| `i2c` | scan | `true` | **configured** | Scans for I2C devices | Pin assignments are listed above. |
| `status_led` | Polarity | `inverted: false` | **configured** | Sets onboard LED polarity | Pin assignment is listed above. |
| Internal Temperature | Sensor platform | `internal_temperature` | **diagnostic** | Reports chip temperature | Chip temperature is not ambient temperature. |
| Internal Temperature | update_interval | `${device_sampling_time}` | **configured** | Sets sampling interval |  |
| Internal Temperature | disabled_by_default | `true` | **configured** | Sets initial entity availability |  |
| Internal Temperature (F) | Sensor platform | `template` | **diagnostic** | Publishes Fahrenheit | Conversion: °C × 9/5 + 32. |
| Internal Temperature (F) | update_interval | `${device_sampling_time}` | **configured** | Sets sampling interval |  |
| Internal Temperature (F) | disabled_by_default | `true` | **configured** | Sets initial entity availability |  |

## Validation

These claims were retained from the earlier YAML header when it was shortened on 2026-10-13. They preserve the original versions and scope; they are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.0
- Recommended ESPHome: 2026.7.4 or newer
- Config validated: ESPHome 2026.7.3 and 2026.8 beta, Weather Sense Basic, 2026-08-22
- Compile validated: ESPHome 2026.7.3 and 2026.8 beta, Weather Sense Basic, 2026-08-22
- Hardware validated: Weather Sense Basic serial upload, logs, web, BME280 and DS18B20, 2026-08-22
- Validation status: Partial hardware validation; corrected LTR390 and battery calibration pending
- Evidence: recipes/projects/weather_sense/basic/documents/validation.md

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Check the exact board revision and the configured GPIO map before wiring. Recipe pin overrides do not validate the package defaults.

## Where to find and references

Component documentation and hardware references are maintained here. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — status_led.html](https://esphome.io/components/status_led.html)
- [esphome.io — i2c.html](https://esphome.io/components/i2c.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — internal_temperature.html](https://esphome.io/components/sensor/internal_temperature.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

[Module catalogue](module-catalogue)
