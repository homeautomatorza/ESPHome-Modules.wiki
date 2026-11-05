# AJ-SR04M Waterproof Ultrasonic Distance Sensor

Provides trigger/echo ultrasonic distance in millimetres, with an optional centimetre helper.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/ultrasonic/aj_sr04m.yaml)

## What it provides

- ultrasonic distance sensor in millimetres
- optional distance helper in centimetres

Named entities or controls in this file:

- AJ-SR04M Distance
- AJ-SR04M Distance (cm)

Configured sections: `substitutions`, `sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Exact breakout/module and revision not identified by this package. |
| Supply voltage | Unknown — verify the module input, not only the chip supply. |
| Recommended supply | Unknown — establish the module requirements first. |
| Logic voltage | Unknown — module connector levels have not been verified. |
| Level converter required? | Yes — retain the signal level shifting required by the package header; verify the exact module interface. |
| Conditions and cautions | The YAML header requires a level-shifted signal before connection to ESP32 GPIO. Confirm the exact module supply and trigger/echo levels; preserve that requirement. |
| Evidence | Package header records a level-shifting requirement; hardware-specific electrical specification is still needed. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `aj_sr04m_pulse_time` | `10us` |
| `aj_sr04m_timeout` | `4m` |
| `aj_sr04m_update_interval` | `${device_sampling_time}` |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |
| `echo_pin` | Not defined here |
| `trigger_pin` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 aj_sr04m: !include
   file: sensors/ultrasonic/aj_sr04m.yaml
   vars:
     trigger_pin: GPIO2
     echo_pin: GPIO3
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_aj_sr04m_distance_mm` | `platform` | `ultrasonic` |
| `${device_internal_name}_aj_sr04m_distance_mm` | `update_interval` | `${aj_sr04m_update_interval}` |
| `${device_internal_name}_aj_sr04m_distance_mm` | `unit_of_measurement` | `mm` |
| `${device_internal_name}_aj_sr04m_distance_cm` | `platform` | `template` |
| `${device_internal_name}_aj_sr04m_distance_cm` | `update_interval` | `${aj_sr04m_update_interval}` |
| `${device_internal_name}_aj_sr04m_distance_cm` | `unit_of_measurement` | `cm` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.0
- Recommended ESPHome: 2026.8.1 or newer
- Config validated: ESPHome 2026.8.1 on 2026-09-03
- Compile validated: ESPHome 2026.8.1 on 2026-09-03
- Hardware validated: Not yet
- Validation status: Fresh beta module. Needs upload and live distance validation.

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- The header calls for level shifting on the 5 V module echo signal before connection to an ESP32 GPIO.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — ultrasonic.html](https://esphome.io/components/sensor/ultrasonic.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

[Module catalogue](module-catalogue)
