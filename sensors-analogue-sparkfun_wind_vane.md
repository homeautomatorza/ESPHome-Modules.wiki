# Sparkfun Windvane

Converts wind-vane analogue readings into direction outputs using the package mapping.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/analogue/sparkfun_wind_vane.yaml)

## What it provides


Named entities or controls in this file:

- ADC wind
- Resistance Sensor
- Wind Heading
- Wind Cardinal Direction

Configured sections: `sensor`, `text_sensor`.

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
 sf_wind_vane: !include 
   file: sensors/analogue/sparkfun_wind_vane.yaml
.   vars:
     pin: GPIO2
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `wind_direction` | `platform` | `adc` |
| `wind_direction` | `pin` | `${pin}` |
| `wind_direction` | `update_interval` | `10s` |
| `${device_internal_name}_resistance_sensor` | `platform` | `resistance` |
| `${device_internal_name}_wind_heading` | `platform` | `template` |
| `${device_internal_name}_wind_heading` | `unit_of_measurement` | `°` |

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

- [esphome.io — ccs811.html](https://esphome.io/components/sensor/ccs811.html)

[Module catalogue](module-catalogue)
