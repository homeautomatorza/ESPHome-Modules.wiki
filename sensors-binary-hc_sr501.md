# HC-SR501 Passive Infrared Sensor

Exposes the motion state from an HC-SR501 PIR output.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/binary/hc_sr501.yaml)

## What it provides

- binary sensor entities

Named entities or controls in this file:

- HC-SR501 Movement

Configured sections: `binary_sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Exact breakout/module and revision not identified by this package. |
| Supply voltage | Unknown — verify the module input, not only the chip supply. |
| Recommended supply | Unknown — establish the module requirements first. |
| Logic voltage | Unknown — module connector levels have not been verified. |
| Level converter required? | Unknown |
| Conditions and cautions | Identify the exact hardware and check its schematic before wiring. |
| Evidence | Hardware-specific electrical evidence not established. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `pin` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 hc_sr501: !include
   file: sensors/binary/hc_sr501.yaml
   vars:
     pin: GPIO14
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_movement` | `platform` | `gpio` |
| `${device_internal_name}_movement` | `pin` | `${pin}` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.4 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Motion validation device, 2026-08-17
- Validation status: Passed serial upload, log check, web check, and PIR movement on/off confirmation with ESPHome 2026.7.4

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/binary_sensor/index.html)
- [esphome.io — gpio.html](https://esphome.io/components/binary_sensor/gpio.html)

[Module catalogue](module-catalogue)
