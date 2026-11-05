# AHT20 or 30 Temperature+Humidity Sensor

Provides AHT temperature/humidity readings with Fahrenheit and dew-point helpers. The current YAML selects the AHT20 variant.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/aht2x_3x.yaml)

## What it provides

- sensor entities

Named entities or controls in this file:

- AHT20 Temperature (C)
- AHT20 Humidity
- AHT20 Temperature (F)
- AHT20 Dew Point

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

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 aht20: !include
   file: sensors/i2c/aht2x_3x.yaml
   vars:
     i2c_address: 0x38
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `aht10` | `platform` | `aht10` |
| `aht10` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_aht20_temperature_f` | `platform` | `template` |
| `${device_internal_name}_aht20_temperature_f` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_aht20_temperature_f` | `unit_of_measurement` | `°F` |
| `${device_internal_name}_aht20_dew_point` | `platform` | `template` |
| `${device_internal_name}_aht20_dew_point` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_aht20_dew_point` | `unit_of_measurement` | `°C` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Basic validation device, 2026-08-02
- Validation status: Hardware validated

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- The header example supplies i2c_address, but the current runtime does not reference that substitution. Do not assume the example changes the address. The runtime explicitly selects AHT20.

## Alternatives

Compare [sht40](sensors-i2c-sht40). It uses a different package or hardware configuration; review its requirements rather than treating it as a drop-in replacement.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — aht10.html](https://esphome.io/components/sensor/aht10.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

[Module catalogue](module-catalogue)
