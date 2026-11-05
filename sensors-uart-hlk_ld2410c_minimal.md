# HLK-LD2410C mmWave Presence Detection Sensor

Provides the LD2410C radar measurements, presence states and configuration controls defined in this package.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/uart/hlk_ld2410c_minimal.yaml)

## What it provides

- LD2410 component configuration
- binary sensor entities
- sensor entities
- switch entities
- button entities
- text sensor entities
- select entities

Named entities or controls in this file:

- LD2410 Presence
- LD2410 Moving Target
- LD2410 Still Target
- LD2410 GPIO Presence
- LD2410 Moving Distance
- LD2410 Still Distance
- LD2410 Move Energy
- LD2410 Still Energy
- LD2410 Detection Distance
- LD2410 Bluetooth
- LD2410 Factory Reset
- LD2410 Restart
- LD2410 Firmware Version
- LD2410 Distance Resolution

Configured sections: `ld2410`, `binary_sensor`, `sensor`, `switch`, `button`, `text_sensor`, `select`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Exact breakout/module and revision not identified by this package. |
| Supply voltage | Unknown — verify the module input, not only the chip supply. |
| Recommended supply | Unknown — establish the module requirements first. |
| Logic voltage | Unknown — module connector levels have not been verified. |
| Level converter required? | Unknown |
| Conditions and cautions | Confirm the module TX output and RX input voltage limits separately; UART baud rate does not establish electrical compatibility. |
| Evidence | Hardware-specific electrical evidence not established. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `presence_pin` | Not defined here |
| `uart_port` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 ld2410c: !include
   file: sensors/uart/hlk_ld2410c_minimal.yaml
   vars:
     presence_pin: GPIO27
     uart_port: ${device_internal_name}_uart_bus1
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `ld2410` | `platform` | `ld2410` |
| `ld2410` | `platform` | `ld2410` |
| `${device_internal_name}_ld2410_gpio_presence` | `platform` | `gpio` |
| `${device_internal_name}_ld2410_gpio_presence` | `pin` | `${presence_pin}` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.4 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Presence validation device, 2026-08-17
- Validation status: Passed serial upload, log check, web check, and LD2410C presence-observed confirmation with ESPHome 2026.7.4

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — ld2410.html](https://esphome.io/components/sensor/ld2410.html)
- [esphome.io — index.html](https://esphome.io/components/binary_sensor/index.html)
- [esphome.io — gpio.html](https://esphome.io/components/binary_sensor/gpio.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — index.html](https://esphome.io/components/switch/index.html)
- [esphome.io — index.html](https://esphome.io/components/button/index.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — index.html](https://esphome.io/components/select/index.html)

[Module catalogue](module-catalogue)
