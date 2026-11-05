# SGP30 eCO2 and TVOC Air Quality Sensor

Provides SGP30 estimated CO2 and total volatile-organic-compound readings with helper outputs.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/sgp30.yaml)

## What it provides

- sensor entities
- text sensor entities

Named entities or controls in this file:

- SGP30 eCO2 RAW
- SGP30 TVOC RAW
- SGP30 eCO2
- SGP30 TVOC
- SGP30 eCO2 Classification
- SGP30 TVOC Level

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
| `humidity` | Not defined here |
| `i2c_address` | Not defined here |
| `temperature` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 sgp30: !include
   file: sensors/i2c/sgp30.yaml
   vars:
     i2c_address: 0x58
```

## Behaviour and setup notes

- Expects ${device_internal_name}_temperature and ${device_internal_name}_humidity to exist for calibration.

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `sgp30` | `platform` | `sgp30` |
| `sgp30` | `address` | `${i2c_address}` |
| `sgp30` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_eco2` | `platform` | `template` |
| `${device_internal_name}_eco2` | `update_interval` | `never` |
| `${device_internal_name}_tvoc` | `platform` | `template` |
| `${device_internal_name}_tvoc` | `update_interval` | `never` |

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
- [esphome.io — sgp30.html](https://esphome.io/components/sensor/sgp30.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — template.html](https://esphome.io/components/text_sensor/template.html)

[Module catalogue](module-catalogue)
