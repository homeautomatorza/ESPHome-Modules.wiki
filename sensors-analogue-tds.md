# Total Dissolved Solids Sensor

Exposes TDS interface voltage and calculated dissolved-solids estimates using the package calibration.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/analogue/tds.yaml)

## What it provides

- sensor entities

Named entities or controls in this file:

- Total Dissolved Solids Voltage
- Total Dissolved Solids Sensor

Configured sections: `sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Exact breakout/module and revision not identified by this package. |
| Supply voltage | Unknown — verify the module input, not only the chip supply. |
| Recommended supply | Unknown — establish the module requirements first. |
| Logic voltage | Unknown — establish the analogue output range. |
| Level converter required? | Unknown |
| Conditions and cautions | Check the maximum signal at the ESP32 ADC input and the selected chip's input limits. Use suitable analogue attenuation/conditioning if required, rather than a digital logic converter. |
| Evidence | Hardware-specific electrical evidence not established. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |
| `pin` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 tds: !include
   file: sensors/analogue/tds.yaml
   vars:
     pin: GPIO63
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_tds_sensor_voltage` | `platform` | `adc` |
| `${device_internal_name}_tds_sensor_voltage` | `pin` | `${pin}` |
| `${device_internal_name}_tds_sensor_voltage` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_tds_sensor_voltage` | `unit_of_measurement` | `V` |
| `${device_internal_name}_tds_sensor` | `platform` | `copy` |
| `${device_internal_name}_tds_sensor` | `unit_of_measurement` | `ppm` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.6.0 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Not yet
- Validation status: Needs validation
- Calibration required: Yes

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Calibrate the actual probe and interface; the supplied calculation is not evidence of measurement accuracy for another installation.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — adc.html](https://esphome.io/components/sensor/adc.html)
- [esphome.io — copy.html](https://esphome.io/components/sensor/copy.html)

[Module catalogue](module-catalogue)
