# VEML7700 Illuminance, Full Spectrum and Estimated Infrared

Reusable I²C light-sensor package with the three outputs tested in Room Sense
Plus C6 Alt. It uses ESPHome's automatic gain/integration-time selection and
lux compensation defaults.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/veml7700.yaml)

<img src="https://raw.githubusercontent.com/homeautomatorza/ESPHome-Modules/dev/.github/images/sensors/i2c/veml7700.png" width="240" alt="VEML7700 light-sensor breakout board">

## What it provides

| Entity | Channel or calculation | Unit | Enabled by default in HA |
| --- | --- | --- | --- |
| VEML7700 Illuminance | ALS visible-light channel | lx | Yes |
| VEML7700 Full Spectrum | WHITE wide-spectrum channel | lx | No |
| VEML7700 Infrared | Estimated `max(WHITE lux − ALS lux, 0)` | lx | No |

Entity IDs use the device prefix followed by `_veml7700_illuminance`,
`_veml7700_full_spectrum` and `_veml7700_infrared`. All three use the
illuminance device class and measurement state class.

The infrared value is a calculated estimate, not a dedicated infrared channel
or a measurement of infrared power. Zero is valid when the WHITE result does
not exceed the ALS result. It does not establish that all physical infrared is
absent. WHITE and ALS have different spectral responses; their displayed lux
values need not follow the ordering suggested by the name “full spectrum.”

`disabled_by_default` controls initial Home Assistant entity enablement. The
local web server can still show those outputs. This module adds no text labels,
automations or thresholds.

## Include in a device

This fragment assumes the device YAML is at the repository root and already
loads a board package with an I²C bus. Adjust the include path for its location.

```yaml
substitutions:
  device_internal_name: room_sensor
  device_sampling_time: 30s

packages:
  veml7700: !include
    file: sensors/i2c/veml7700.yaml
    vars:
      i2c_address: 0x10
```

Required substitutions are `device_internal_name` and `device_sampling_time`.
Pass `i2c_address: 0x10` through the include variables. The chip's 7-bit address
is fixed; the variable follows the framework's sensor-package convention.

The module needs an existing I²C bus, assigns no GPIOs and requires no secrets.
For multiple I²C buses, select the intended bus in the assembled configuration;
that arrangement was not part of this hardware test.

## Power and logic levels

| Field | Value |
| --- | --- |
| Hardware assessed | VEML7700 breakout used in Room Sense Plus C6 Alt; exact board revision not recorded. |
| Supply voltage | Chip: 2.5–3.6 V. The recipe powers breakout VIN from the C6 3.3 V rail. |
| Recommended supply | 3.3 V for the documented breakout build; verify other module input specifications. |
| Logic voltage | 3.3 V ESP32 I²C bus; check the module pull-up rail. |
| Level converter required? | Depends — unnecessary with compatible 3.3 V lines and pull-ups; reassess other breakouts. |
| Conditions and cautions | Breakout VIN ratings depend on onboard circuitry; this package does not establish 5 V compatibility. |
| Evidence | Detection at 0x10 and all three outputs observed on ESP32-C6, 2026-11-11. |

The bare VEML7700 chip uses a 2.5–3.6 V supply. A breakout's VIN specification
depends on its regulator and circuitry; do not infer 5 V compatibility from
this package or photograph. Check the actual breakout and use pull-ups
compatible with the controller's 3.3 V I²C bus.

The tested C6 build used SDA GPIO14 and SCL GPIO18, assigned by its board
package, at 50 kHz. These pins are not imposed by this sensor module.

## Validation and approval

- Module version: **2026.0.0**.
- Configuration accepted by ESPHome **2026.10.0** on 2026-11-11.
- Pascal built and ran the three-output configuration on **2026.11.0b3** with
  an ESP32-C6 Super Mini and a VEML7700 breakout, alongside SHT40 on the same bus.
- The device detected `0x10` and reported the outputs every 30 seconds. Supplied
  logs and web view showed the expected names, icons, units and live readings.
- Example observed values: 285.6 lx illuminance, 270.6 lx full spectrum and
  0.0 lx estimated infrared. These demonstrate operation, not calibrated accuracy.
- The tested sensor block was extracted without changing its runtime settings.
  After resolving the include address, the complete expanded device configuration
  matched the tested inline configuration exactly.
- Pascal approved the extracted module on **2026-11-11** and the final project
  and documentation promotion on **2026-11-12**.

The running firmware confirms a successful build; a separate compiler transcript
was not supplied. Calibration, long-term stability and other board/bus
combinations are outside the recorded test scope. Home Assistant device-page
readings were confirmed after the complete sensor stack was connected on 2026-11-11.

## References

- [ESPHome VEML7700 component](https://esphome.io/components/sensor/veml7700/)
- [Vishay VEML7700 datasheet](https://www.vishay.com/docs/84286/veml7700.pdf)
- [Room Sense Plus C6 Alt](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/recipes/projects/room_sense/plus_c6/README.md)
- [Module catalogue](module-catalogue)
- [Validation levels](validation)
