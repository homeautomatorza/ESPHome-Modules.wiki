# TTP223 Capacitive Touch Button

Exposes the state of a TTP223 capacitive-touch module.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/binary/ttp223.yaml)

## What it provides

- a binary sensor showing the raw touch state
- a template switch that toggles each time the button is touched

Named entities or controls in this file:

- TTP223 Capacitive Touch Button
- TTP223 Touch Switch

Configured sections: `binary_sensor`, `switch`.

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
 ttp223: !include
   file: sensors/binary/ttp223.yaml
   vars:
     pin: GPIO0
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_tt223_touch_button` | `platform` | `gpio` |
| `${device_internal_name}_tt223_touch_button` | `pin` | `${pin}` |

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

- [esphome.io — index.html](https://esphome.io/components/binary_sensor/index.html)
- [esphome.io — gpio.html](https://esphome.io/components/binary_sensor/gpio.html)
- [esphome.io — index.html](https://esphome.io/components/switch/index.html)
- [esphome.io — template.html](https://esphome.io/components/switch/template.html)

[Module catalogue](module-catalogue)
