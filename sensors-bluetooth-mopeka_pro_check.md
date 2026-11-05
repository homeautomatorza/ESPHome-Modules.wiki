# Mopeka Pro Check BLE Sensor

Provides the Mopeka Pro Check readings selected by the package for a specified Bluetooth device.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/bluetooth/mopeka_pro_check.yaml)

## What it provides

- sensor entities

Named entities or controls in this file:

- LPG Sensor Temp
- LPG Level
- LPG Distance
- LPG Sensor battery level

Configured sections: `sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Mopeka Pro Check BLE sensor; exact hardware revision not recorded. |
| Supply voltage | Internal battery; battery specification not verified here. |
| Recommended supply | Use the battery specified for the sensor revision. |
| Logic voltage | Not applicable — BLE communication, no wired sensor logic connection. |
| Level converter required? | Not applicable |
| Conditions and cautions | This assessment concerns the BLE sensor link, not the ESP32 host's own power supply. |
| Evidence | The package uses the Mopeka BLE integration; electrical battery details remain unverified. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_name` | Not defined here |
| `distance_empty` | Not defined here |
| `distance_full` | Not defined here |
| `mac_address` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 mopeka_pro_check: !include
   file: sensors/mopeka_pro_check.yaml
   vars:
     mac_address: ff:ff:ff:ff:ff:ff
     distance_full: 26cm
     distance_empty: 1cm
     percentage_low: 10
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `mopeka_pro_check` | `platform` | `mopeka_pro_check` |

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
- [esphome.io — mopeka_pro_check.html](https://esphome.io/components/sensor/mopeka_pro_check.html)

[Module catalogue](module-catalogue)
