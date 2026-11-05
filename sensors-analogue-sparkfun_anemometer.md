# Sparkfun Anemometer

Converts anemometer pulses into wind-speed readings and derived average/scale outputs.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/analogue/sparkfun_anemometer.yaml)

## What it provides


Named entities or controls in this file:

- Wind Speed (KPH)
- Wind Speed (MPH)
- Wind Speed (Knots)
- Wind Speed Average (KPH)
- Wind Speed Average (MPH)
- Wind Speed Average (Knots)
- Beaufort Wind Scale

Configured sections: `substitutions`, `sensor`, `text_sensor`.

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
| `pin` | Not defined here |
| `wind_average_send_every` | `"12"` |
| `wind_average_update_interval` | `5s` |
| `wind_average_window_size` | `"120"` |
| `wind_speed_update_interval` | `5s` |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 sf_anemometer: !include 
   file: sensors/analogue/sparkfun_anemometer.yaml
.   vars:
     pin: GPIO14
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_wind_speed_kph` | `platform` | `pulse_counter` |
| `${device_internal_name}_wind_speed_kph` | `pin` | `${pin}` |
| `${device_internal_name}_wind_speed_kph` | `update_interval` | `${wind_speed_update_interval}` |
| `${device_internal_name}_wind_speed_kph` | `unit_of_measurement` | `km/h` |
| `${device_internal_name}_wind_speed_mph` | `platform` | `template` |
| `${device_internal_name}_wind_speed_mph` | `update_interval` | `${wind_speed_update_interval}` |
| `${device_internal_name}_wind_speed_mph` | `unit_of_measurement` | `mph` |
| `${device_internal_name}_wind_speed_knots` | `platform` | `template` |
| `${device_internal_name}_wind_speed_knots` | `update_interval` | `${wind_speed_update_interval}` |
| `${device_internal_name}_wind_speed_knots` | `unit_of_measurement` | `knots` |
| `${device_internal_name}_wind_speed_average_kph` | `platform` | `template` |
| `${device_internal_name}_wind_speed_average_kph` | `update_interval` | `${wind_average_update_interval}` |
| `${device_internal_name}_wind_speed_average_kph` | `unit_of_measurement` | `km/h` |
| `${device_internal_name}_wind_speed_average_mph` | `platform` | `template` |
| `${device_internal_name}_wind_speed_average_mph` | `update_interval` | `${wind_average_update_interval}` |
| `${device_internal_name}_wind_speed_average_mph` | `unit_of_measurement` | `mph` |
| `${device_internal_name}_wind_speed_average_knots` | `platform` | `template` |
| `${device_internal_name}_wind_speed_average_knots` | `update_interval` | `${wind_average_update_interval}` |
| `${device_internal_name}_wind_speed_average_knots` | `unit_of_measurement` | `knots` |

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
