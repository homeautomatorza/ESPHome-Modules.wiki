# BME280 Temperature, Pressure and Humidity Sensor

Provides BME280 temperature, humidity and pressure readings with the package helper calculations.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/bme280.yaml)

## What it provides

- sensor entities

Named entities or controls in this file:

- BME280 Temperature RAW
- BME280 Atmospheric Pressure RAW
- BME280 Humidity RAW
- BME280 Temperature (F)
- BME280 Temperature (C)
- BME280 Humidity
- BME280 Atmospheric Pressure
- BME280 Dew Point

Configured sections: `sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Exact breakout/module and revision not identified by this package. |
| Supply voltage | Unknown — verify the module input, not only the chip supply. |
| Recommended supply | Unknown — establish the module requirements first. |
| Logic voltage | Unknown — module connector levels have not been verified. |
| Level converter required? | Unknown |
| Conditions and cautions | Check onboard regulation and level shifting separately. Verify SDA/SCL pull-ups are compatible with the 3.3 V bus; a regulator alone does not establish logic compatibility. |
| Evidence | Hardware-specific electrical evidence not established. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |
| `i2c_address` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 bme280: !include
   file: sensors/i2c/bme280.yaml
   vars:
     i2c_address: 0x77
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `bme280_i2c` | `platform` | `bme280_i2c` |
| `bme280_i2c` | `address` | `${i2c_address}` |
| `bme280_i2c` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_bme280_temperature_f` | `platform` | `template` |
| `${device_internal_name}_bme280_temperature_f` | `update_interval` | `never` |
| `${device_internal_name}_bme280_temperature_f` | `unit_of_measurement` | `°F` |
| `${device_internal_name}_bme280_temperature_c` | `platform` | `template` |
| `${device_internal_name}_bme280_temperature_c` | `update_interval` | `never` |
| `${device_internal_name}_bme280_temperature_c` | `unit_of_measurement` | `°C` |
| `${device_internal_name}_bme280_humidity` | `platform` | `template` |
| `${device_internal_name}_bme280_humidity` | `update_interval` | `never` |
| `${device_internal_name}_bme280_humidity` | `unit_of_measurement` | `%` |
| `${device_internal_name}_bme280_pressure` | `platform` | `template` |
| `${device_internal_name}_bme280_pressure` | `update_interval` | `never` |
| `${device_internal_name}_bme280_pressure` | `unit_of_measurement` | `hPa` |
| `${device_internal_name}_bme280_dew_point` | `platform` | `template` |
| `${device_internal_name}_bme280_dew_point` | `unit_of_measurement` | `°C` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.6.0 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Not yet
- Validation status: Needs validation

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — bme280.html](https://esphome.io/components/sensor/bme280.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

[Module catalogue](module-catalogue)
