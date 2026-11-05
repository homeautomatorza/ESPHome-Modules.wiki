# Bluetooth Common Component

Configures Bluetooth LE scanning and diagnostic entities for devices that support this package.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/network/bluetooth.yaml)

## What it provides

- ESP32 BLE radio configuration
- BLE tracker configuration
- Bluetooth proxy configuration
- binary sensor entities
- text sensor entities
- sensor entities

Named entities or controls in this file:

- Bluetooth LE Status
- Bluetooth LE Devices Scanner

Configured sections: `esp32_ble`, `esp32_ble_tracker`, `bluetooth_proxy`, `binary_sensor`, `text_sensor`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  bluetooth: !include common/network/bluetooth.yaml
```

## Behaviour and setup notes

- Do not use with web server or screens with bluetooth unless there is a lot of RAM on the device!
- Switches do not seen to work!

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_ble_status` | `platform` | `template` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.6.0 or newer
- Config validated: Not yet
- Compile validated: Not yet
- Hardware validated: Not yet
- Validation status: Not tested

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — esp32_ble.html](https://esphome.io/components/esp32_ble.html)
- [esphome.io — esp32_ble_tracker.html](https://esphome.io/components/esp32_ble_tracker.html)
- [esphome.io — bluetooth_proxy.html](https://esphome.io/components/bluetooth_proxy.html)
- [esphome.io — index.html](https://esphome.io/components/binary_sensor/index.html)
- [esphome.io — template.html](https://esphome.io/components/binary_sensor/template.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — ble_scanner.html](https://esphome.io/components/text_sensor/ble_scanner.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

[Module catalogue](module-catalogue)
