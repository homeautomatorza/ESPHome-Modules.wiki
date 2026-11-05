# Common Settings

Provides the shared device baseline: logging, encrypted native API, OTA, recovery controls, network configuration and device diagnostics.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/core/settings.yaml)

## What it provides

- ESPHome project-level options
- logger configuration
- Home Assistant native API service
- OTA update configuration
- safe mode configuration
- mDNS configuration
- network stack configuration
- binary sensor entities
- text sensor entities
- button entities
- switch entities

Named entities or controls in this file:

- Status
- ESPHome Version
- Uptime
- Enter Safe Mode
- Restart
- Use Safe Mode

Configured sections: `esphome`, `logger`, `api`, `ota`, `safe_mode`, `mdns`, `network`, `binary_sensor`, `text_sensor`, `button`, `switch`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_friendly_name` | Not defined here |
| `device_internal_name` | Not defined here |
| `device_wifi_name` | Not defined here |

Secret bindings: `api_encryption_key`. Keep values in the device secrets file.

### OTA encryption and migration

The current package configures API encryption and the `esphome` OTA platform,
but does not set OTA `encryption:` or an OTA password. API encryption by itself
does not require encrypted OTA. The recorded ESPHome `2026.7.3` validation
predates encrypted OTA support, which was introduced in `2026.9.0`.

For a new serial installation using ESPHome `2026.9.0` or newer, the recommended
OTA configuration reuses the existing API encryption key:

```yaml
ota:
  - platform: esphome
    encryption:
```

This is an opt-in configuration example, not a setting already supplied by
this package or a claim of new hardware validation.

For an existing device that requires an OTA password:

1. Keep its existing OTA password and API encryption key in the configuration.
   Build and install with ESPHome `2026.9.0` or newer. Do not add the OTA
   `encryption:` block yet. Confirm the device log reports
   `Encryption: offered, plaintext accepted`.
2. Add `encryption:` under the `esphome` OTA platform and remove its `password:`.
   Build and install again. Confirm the device log reports `Encryption: required`.

The API key must match the running device, including a key provisioned by Home
Assistant. Do not generate a replacement key as part of this migration.
Removing the OTA password before the first upload causes
`ESP requests password, but no password given!`. An API encryption key cannot
satisfy the old firmware's password check.

If the password is unavailable, use USB/serial recovery, or web-server OTA only
if the installed firmware supports it. Web-server OTA is a separate upload path;
the native OTA encryption setting does not encrypt its HTTP upload.

Follow the [official OTA migration guide](https://esphome.io/components/ota/esphome/#enabling-encryption-on-an-existing-device)
for the full procedure and other device configurations.

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  settings: !include common/core/settings.yaml
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_status` | `platform` | `status` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Basic validation device, 2026-08-02
- Validation status: Hardware validated
- This shared package enforces the project baseline with min_version.

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — esphome.html](https://esphome.io/components/esphome.html)
- [esphome.io — logger.html](https://esphome.io/components/logger.html)
- [esphome.io — api.html](https://esphome.io/components/api.html)
- [esphome.io — ota.html](https://esphome.io/components/ota.html)
- [esphome.io — safe_mode.html](https://esphome.io/components/safe_mode.html)
- [esphome.io — mdns.html](https://esphome.io/components/mdns.html)
- [esphome.io — network.html](https://esphome.io/components/network.html)
- [esphome.io — index.html](https://esphome.io/components/binary_sensor/index.html)
- [esphome.io — status.html](https://esphome.io/components/binary_sensor/status.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — version.html](https://esphome.io/components/text_sensor/version.html)
- [esphome.io — uptime.html](https://esphome.io/components/text_sensor/uptime.html)
- [esphome.io — index.html](https://esphome.io/components/button/index.html)
- [esphome.io — index.html](https://esphome.io/components/switch/index.html)
- [esphome.io — restart.html](https://esphome.io/components/switch/restart.html)

[Module catalogue](module-catalogue)
