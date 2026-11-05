# WiFi Dynamic IP Component for ESP32

Configures a Wi-Fi connection using dynamic addressing and secret-backed credentials.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/network/wifi_dynamicip.yaml)

## What it provides

- WiFi network configuration

Configured sections: `wifi`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_wifi_name` | Not defined here |

Secret bindings: `wifi_password`, `wifi_ssid`. Keep values in the device secrets file.

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  wifi: !include common/network/wifi_dynamicip.yaml
```

## Behaviour and setup notes

- Requires the following substitution in the device file:
- device_internal_name
- Requires the following secrets:
- wifi_ssid
- wifi_password If you want to use Improv via BLE add the 2 lines below to your device file esp32_improv: authorizer: none #does not require a binary sensor, reduces security

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Not yet
- Validation status: Needs validation

Read [Validation](validation) before treating an entry as tested hardware.

## Alternatives

Compare [wifi_fixedip](common-network-wifi_fixedip). It uses a different package or hardware configuration; review its requirements rather than treating it as a drop-in replacement.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — wifi.html](https://esphome.io/components/wifi.html)

[Module catalogue](module-catalogue)
