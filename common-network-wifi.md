# WiFi Common Component for ESP32

Provides Wi-Fi diagnostic entities and radio controls. Pair it with the selected network connection package.

**Documentation status:** Approved for development-channel publication on 2026-12-09; validation scope is recorded below.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/network/wifi.yaml)

## What it provides

- global state helpers
- captive portal fallback
- sensor entities
- text sensor entities
- switch entities
- interval automations

Named entities or controls in this file:

- Connected Channel
- WiFi Signal dBm
- WiFi Signal Percentage
- IP Address
- Connected SSID
- Mac Wifi Address
- DNS Address
- Wifi Signal Strength
- WiFi Radio Switch

Configured sections: `globals`, `captive_portal`, `sensor`, `text_sensor`, `switch`, `interval`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  wifi: !include common/network/wifi.yaml
```

## Behaviour and setup notes

- Requires the following substitution in the device file:
- device_ip_address
- device_internal_name
- device_wifi_name
- device_sampling_time
- Requires the following secrets:
- wifi_ssid
- subnet_address
- gateway_address
- subnet_address
- dns_address (Optional)

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_wifi_signal_db` | `platform` | `wifi_signal` |
| `${device_internal_name}_wifi_signal_db` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_wifi_signal_percentage` | `platform` | `copy` |
| `${device_internal_name}_wifi_signal_percentage` | `unit_of_measurement` | `%` |

## Connected Channel — ESPHome 2026.12.0b2

Revision `2026.0.2` adds the numeric `wifi_info.channel` diagnostic, named **Connected Channel**, with ID `${device_internal_name}_wifi_connected_channel`. It is disabled by default in Home Assistant and appears in the Wi-Fi Diagnostic web group. Enable the entity in Home Assistant when needed.

The sensor publishes on Wi-Fi connection-state updates. Do not add `update_interval` under `channel`; ESPHome 2026.12.0b2 rejects it. Use ESPHome `2026.12.0b2` as this revision's supported baseline. Compatibility with older releases has not been established for the addition.

Pascal confirmed operation on an ESP32-C3 Super Mini, with channel 6 displayed, and signed off the addition for ESPHome `2026.12.0b2` on 2026-12-09. Configuration schema checks also passed on that version. No compiler transcript was supplied; the running C3 result is the physical evidence. Other boards and reconnection behavior are not covered by this approval.

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Basic validation device, 2026-08-02
- Human-readable signal labels reviewed: 2026-08-16
- Human-readable signal labels revalidated: OTA reinstall, 2026-08-16
- Validation status: Hardware validated

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — globals.html](https://esphome.io/components/globals.html)
- [esphome.io — captive_portal.html](https://esphome.io/components/captive_portal.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — wifi_signal.html](https://esphome.io/components/sensor/wifi_signal.html)
- [esphome.io — copy.html](https://esphome.io/components/sensor/copy.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — wifi_info.html](https://esphome.io/components/text_sensor/wifi_info.html)
- [esphome.io — template.html](https://esphome.io/components/text_sensor/template.html)
- [esphome.io — index.html](https://esphome.io/components/switch/index.html)
- [esphome.io — template.html](https://esphome.io/components/switch/template.html)
- [esphome.io — interval.html](https://esphome.io/components/interval.html)
- [www.cisco.com — 116057-site-survey-guidelines-wlan-00.html](https://www.cisco.com/c/en/us/support/docs/wireless/5500-series-wireless-controllers/116057-site-survey-guidelines-wlan-00.html)
- [digital.nhs.uk — reference](https://digital.nhs.uk/services/networks-and-connectivity-centre-of-excellence/connectivity-hub/advice-and-guidance/wi-fi-metrics-and-measures/assessing-wi-fi-performance-metrics/)

[Module catalogue](module-catalogue)
