# WiFi Fixed IP Component for ESP32

Configures a Wi-Fi connection using device-supplied static network settings and secret-backed credentials.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/network/wifi_fixedip.yaml)

## What it provides

- WiFi network configuration

Configured sections: `wifi`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_ip_address` | Not defined here |
| `device_wifi_name` | Not defined here |

Secret bindings: `gateway_address`, `subnet_address`, `wifi_password`, `wifi_ssid`. Keep values in the device secrets file.

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  wifi: !include common/network/wifi_fixedip.yaml
```

## Behaviour and setup notes

- Requires the following substitution in the device file:
- device_ip_address
- device_internal_name
- Requires the following secrets:
- wifi_ssid
- subnet_address
- gateway_address
- dns_address (Optional)

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Basic validation device, 2026-08-02
- Validation status: Hardware validated

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Review access and network settings for the intended installation. Do not publish real credentials or private network settings.

## Alternatives

Compare [wifi_dynamicip](common-network-wifi_dynamicip). It uses a different package or hardware configuration; review its requirements rather than treating it as a drop-in replacement.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — wifi.html](https://esphome.io/components/wifi.html)

[Module catalogue](module-catalogue)
