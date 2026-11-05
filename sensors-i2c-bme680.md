# BME680 Temperature, Pressure, Humidity and Gas Sensor

Provides the BME680 environmental measurements and configured helper outputs.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/bme680.yaml)

## What it provides

- sensor entities
- text sensor entities

Named entities or controls in this file:

- BME680 Temperature
- BME680 Pressure
- BME680 Humidity
- BME680 Gas Resistance
- BME680 Air Quality
- BME680 Temperature (F)
- BME680 Dew Point
- BME680 Air Quality Classification

Configured sections: `sensor`, `text_sensor`.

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
 bme680: !include
   file: sensors/i2c/bme680.yaml
   vars:
     i2c_address: 0x76
```

## Behaviour and setup notes

- Untested

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `bme680` | `platform` | `bme680` |
| `bme680` | `address` | `${i2c_address}` |
| `bme680` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_bme680_air_quality` | `platform` | `template` |
| `${device_internal_name}_bme680_air_quality` | `update_interval` | `never` |
| `${device_internal_name}_bme680_temperature_f` | `platform` | `template` |
| `${device_internal_name}_bme680_temperature_f` | `update_interval` | `never` |
| `${device_internal_name}_bme680_temperature_f` | `unit_of_measurement` | `°F` |
| `${device_internal_name}_bme680_dew_point` | `platform` | `template` |
| `${device_internal_name}_bme680_dew_point` | `unit_of_measurement` | `°C` |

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
- [esphome.io — bme680.html](https://esphome.io/components/sensor/bme680.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — template.html](https://esphome.io/components/text_sensor/template.html)

[Module catalogue](module-catalogue)
