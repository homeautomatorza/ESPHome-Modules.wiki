# SHT40 Temperature and humidity sensor

Provides SHT40 temperature and humidity readings with helper calculations.

**Documentation status:** Approved by Pascal, 2026-11-12. Module version `2026.0.0`.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/sht40.yaml)

## What it provides

- sensor entities

Named entities or controls in this file:

- SHT40 Temperature (F)
- SHT40 Temperature (C)
- SHT40 Humidity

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
 sht40: !include
   file: sensors/i2c/sht40.yaml
   vars:
     i2c_address: 0x44
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `sht4x` | `platform` | `sht4x` |
| `sht4x` | `address` | `${i2c_address}` |
| `sht4x` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_sht40_temperature_f` | `platform` | `template` |
| `${device_internal_name}_sht40_temperature_f` | `update_interval` | `never` |
| `${device_internal_name}_sht40_temperature_f` | `unit_of_measurement` | `°F` |
| `${device_internal_name}_sht40_temperature_c` | `platform` | `template` |
| `${device_internal_name}_sht40_temperature_c` | `update_interval` | `never` |
| `${device_internal_name}_sht40_temperature_c` | `unit_of_measurement` | `°C` |
| `${device_internal_name}_sht40_humidity` | `platform` | `template` |
| `${device_internal_name}_sht40_humidity` | `update_interval` | `never` |
| `${device_internal_name}_sht40_humidity` | `unit_of_measurement` | `%` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.6.0 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: ESP32-C6 Super Mini with SHT40, 2026-11-11; web and HA temperature/humidity readings observed.
- Validation status: Hardware tested and approved by Pascal, 2026-11-12.

The C6 project also uses the Celsius temperature and humidity entities for SGP40
compensation. Its configuration passed ESPHome `2026.10.0`; the running device
reports a successful `2026.11.0b3` firmware build. No calibrated accuracy claim
is made by those observations.

Read [Validation](validation) before treating an entry as tested hardware.

## Alternatives

Compare [aht2x_3x](sensors-i2c-aht2x_3x). It uses a different package or hardware configuration; review its requirements rather than treating it as a drop-in replacement.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — sht4x.html](https://esphome.io/components/sensor/sht4x.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

[Module catalogue](module-catalogue)
