# Sun Sensor

Provides sunrise, sunset, elevation and azimuth information from the configured location and time source.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/core/sun.yaml)

## What it provides

- sun component configuration
- text sensor entities
- sensor entities

Named entities or controls in this file:

- Sun Next Sunrise
- Sun Next Sunset
- Sun Elevation
- Sun Azimuth

Configured sections: `sun`, `text_sensor`, `sensor`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `location_latitude` | Not defined here |
| `location_longitude` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 sun: !include common/core/sun.yaml
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `sun` | `platform` | `sun` |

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

- [esphome.io — sun.html](https://esphome.io/components/sun.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)

[Module catalogue](module-catalogue)
