# Common Settings

Provides the shared device baseline: logging, encrypted native API, OTA, recovery controls, network configuration and device diagnostics.

**Documentation status:** Approved for development-channel publication on 2026-12-09; validation scope is recorded below.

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

Configured sections: `esphome`, `logger`, `api`, `ota`, `safe_mode`, `mdns`, `network`, `store_yaml`, `binary_sensor`, `text_sensor`, `button`, `switch`.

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

### Stored YAML and recovery keys

Settings revision `2026.0.1b` enables `store_yaml` on HAZA `dev` for ESPHome `2026.12.0b2`, using the public defaults below. Physical recovery with this redacted profile remains pending; the successful C3 test used the private profile.

```yaml
store_yaml:
  include_secrets: false
  allow_unencrypted: false
```

`store_yaml` keeps local build YAML in the firmware for later recovery. With `allow_unencrypted: false`, ESPHome requires an API encryption key in the build configuration, and recovery from an encrypted API requires the running device's key. If the original files and API encryption key are both lost, the YAML stored on the device cannot be downloaded through its encrypted API. Having a copy inside the firmware does not solve that lost-key problem. Keep a separate protected backup of the key and credentials. The device's stored YAML is a second recovery source, not the only backup.

`allow_unencrypted: true` permits building `store_yaml` without API encryption. It does not disable an existing `api.encryption.key`, permit plaintext connections to an encrypted API, or provide a lost-key bypass. In this framework the settings package already configures an encrypted API; changing only the `store_yaml` flag therefore does not remove the key requirement when connecting. A recovery policy that deliberately uses an unencrypted API must be selected before the files or key are lost; a local YAML edit cannot change firmware already running on a device.

For an isolated lab where recovery without an API key is deliberately preferred, an unencrypted API may be considered together with `allow_unencrypted: true` and `include_secrets: false`. Any client able to reach that unencrypted API can download the stored YAML. This is a security/recovery trade-off, not the production default; it also needs an explicit change to this framework's normal encrypted-API policy.

Keep `include_secrets: false` for production deployment and Git publication, as agreed by Pascal. With `true`, the original YAML and secret files are embedded with their contents intact; treat the resulting firmware and recovered files as credential-bearing material. A secret-bearing storage profile was used only for the earlier development recovery test. Do not combine secret-bearing storage with an unencrypted API. Even with secrets excluded, review recovered files for sensitive custom values before sharing them.

Recovery also depends on what was captured: remote packages and non-YAML assets need their own backups or sources. Recovered, redacted secret files need their values restored before rebuilding. Pascal recovered YAML from the physical C3 on 2026-12-09 and approved this feature for the beta/dev channel on ESPHome `2026.12.0b2`. Inspection found 10 YAML files; all seven non-secret files matched their current sources byte for byte. The recovered Desktop wrapper still references an original source directory by absolute path, so that reference needs adjustment for an independent restore. Recovery without the API key and a rebuild solely from the recovered files remain untested. This approval does not change the production/public `include_secrets: false` policy.

Checked against the installed ESPHome `2026.12.0b2` component validation code. See the [official Store YAML documentation](https://next.esphome.io/components/store_yaml/) for the options and recovery procedure; that development page may describe a newer release.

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

## ESPHome 2026.12.0b2 redaction compatibility

This beta can reject source generation when sensitive values come only from uncaptured remote packages, or when a captured secrets file itself uses `!include`. Configuration validation alone does not exercise stored-YAML generation. Keep `include_secrets: false`; use explicit local `!secret` bindings and a supported capture layout. Do not solve this by publishing real credentials or turning on secret-bearing storage for installed devices.

Eleven online devices completed compile, OTA and reconnection checks with redacted storage on 2026-12-09. Their deployment bindings were adapted to the beta redactor; this does not establish compatibility for arbitrary secret-file layouts. Physical download/rebuild of this redacted fleet profile remains untested. The earlier secret-bearing C3 recovery result remains separate.
