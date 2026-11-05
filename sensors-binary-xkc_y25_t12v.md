# Non-Contact Digital Water Level Sensor

Exposes the contactless liquid-level module output as a binary state.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/binary/xkc_y25_t12v.yaml)

## What it provides

- binary sensor entities

Named entities or controls in this file:

- Water Level

Configured sections: `binary_sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | DFRobot SEN0204 / XKC-Y25-T12V; verify the adapter and sensor revision. |
| Supply voltage | 5–24 V |
| Recommended supply | 5 V sensor supply with a verified 3.3 V-safe signal interface. |
| Logic voltage | Sensor output-high follows its input supply voltage. |
| Level converter required? | Yes — translate/attenuate the sensor output for 3.3 V ESP32 GPIO unless an existing adapter is verified to provide a safe output. |
| Conditions and cautions | The sensor output must not be connected directly to ESP32 GPIO at its native supply voltage. Preserve the level shifting recorded in this package's hardware evidence. |
| Evidence | [DFRobot SEN0204 specification and version notes](https://wiki.dfrobot.com/sen0204/) |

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
 xkc_y25_t12v: !include
   file: sensors/binary/xkc_y25_t12v.yaml
   vars:
     pin: GPIO14
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_water_level` | `platform` | `gpio` |
| `${device_internal_name}_water_level` | `pin` | `${pin}` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.8.1 or newer
- Config validated: ESPHome 2026.8.1
- Compile validated: ESPHome 2026.8.1
- Hardware validated: Hydro Sense Basic validation device, 2026-08-25
- Validation status: Hardware validated with a level-shifted SEN0204 / XKC-Y25-T12V sensor on GPIO1. Observed polarity is true = liquid detected and false = no liquid detected.

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/binary_sensor/index.html)
- [esphome.io — gpio.html](https://esphome.io/components/binary_sensor/gpio.html)

[Module catalogue](module-catalogue)
