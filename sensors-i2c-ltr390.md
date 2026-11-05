# LTR390 UV Sensor

Provides the LTR390 light/UV readings and helper classifications defined in the package.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/ltr390.yaml)

## What it provides

- sensor entities
- text sensor entities

Named entities or controls in this file:

- LTR390 UV Index
- LTR390 UV Sensor
- LTR390 Light
- LTR390 Ambient Light
- LTR390 Illuminance Human Readable
- LTR390 UV Exposure Level

Configured sections: `sensor`, `text_sensor`.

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
| `device_sampling_time` | Not defined here |
| `i2c_address` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 ltr390: !include
   file: sensors/i2c/ltr390.yaml
   vars:
     i2c_address: 0x53
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `ltr390` | `platform` | `ltr390` |
| `ltr390` | `address` | `${i2c_address}` |
| `ltr390` | `update_interval` | `${device_sampling_time}` |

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
- [esphome.io — ltr390.html](https://esphome.io/components/sensor/ltr390.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — template.html](https://esphome.io/components/text_sensor/template.html)
- [www.iso.org — 76342.html](https://www.iso.org/standard/76342.html)
- [ies.org — reference](https://ies.org/standards/lighting-library/illuminance-selector-faqs/)
- [www.who.int — radiation-the-ultraviolet-%28uv%29-index](https://www.who.int/news-room/questions-and-answers/item/radiation-the-ultraviolet-%28uv%29-index)
- [www.icnirp.org — uv-index.html](https://www.icnirp.org/en/applications/uv-index/uv-index.html)

[Module catalogue](module-catalogue)
