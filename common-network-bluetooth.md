# Bluetooth Common Component

Configures Bluetooth LE scanning and diagnostic entities for devices that support this package.

**Documentation status:** Approved for development-channel publication on 2026-12-09; validation scope is recorded below.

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
- Bluetooth Switch

Configured sections: `esp32_ble`, `esp32_ble_tracker`, `bluetooth_proxy`, `binary_sensor`, `text_sensor`, `switch`.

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
- The native Bluetooth Switch was confirmed working by Pascal on the C3 with ESPHome `2026.12.0b2`. The commented alpha controls remain untested.

### BLE Diagnostic web group

The shared web-server package defines `ble_group` as **BLE Diagnostic**. This package assigns Bluetooth LE Status (with Pascal's Bluetooth icon), Bluetooth Switch and Bluetooth LE Devices Scanner to it, in that order. Include `common/network/webserver.yaml` for the named group.

Pascal approved the rendered C3 layout on 2026-12-09 after confirming native switch OFF/ON operation. Scanning advertisements was also observed. Active proxy client connections and the commented alpha controls are outside that approval.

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

### C3 result on ESPHome 2026.12.0b2

**PASS — current configuration hardware validated on the C3 Super Mini with ESPHome `2026.12.0b2`, approved by Pascal on 2026-12-09.** BLE scanning, native Bluetooth Switch OFF/ON, status and the BLE Diagnostic layout were observed or confirmed by Pascal. The current C3 configuration also passed isolated configuration validation and a complete firmware build with synthetic credentials on that version.

The preceding “Not yet” entries preserve the historical pre-test header record and are superseded for this C3 configuration. Other-board behavior, active proxy-client connections and commented alpha controls remain separate tests. No additional compilation, upload or hardware operation was performed merely to record this approval.

Read [Validation](validation) before extending this evidence to other boards or features.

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
