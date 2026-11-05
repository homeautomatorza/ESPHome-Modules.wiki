# AS3935 Lightning Sensor

Configures the AS3935 lightning detector and its exposed detection data.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/as3935.yaml)

## What it provides


Named entities or controls in this file:

- Lightning Energy
- Storm Distance
- Lightning Counter
- Storm Alert

Configured sections: `as3935_i2c`, `sensor`, `number`, `binary_sensor`.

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
| `i2c_address` | Not defined here |
| `irq_pin` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 as3935_i2c: !include 
   file: sensors/i2c/as3935.yaml
   vars:
     i2c_address: 0x03
     irq_pin: GPIOxx
```

## Behaviour and setup notes

- Untested

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `as3935` | `platform` | `as3935` |
| `${device_internal_name}_lightning_counter` | `platform` | `template` |
| `${device_internal_name}_lightning_counter` | `unit_of_measurement` | `pcs` |
| `${device_internal_name}_storm_alert` | `platform` | `as3935` |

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

- [esphome.io — as3935.html](https://esphome.io/components/sensor/as3935.html)

[Module catalogue](module-catalogue)
