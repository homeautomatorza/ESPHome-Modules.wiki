# Commonly used fonts

Defines shared display fonts and sizes. A display layout selects the IDs it needs.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/display/fonts.yaml)

## What it provides

- shared font definitions

Configured sections: `font`.

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  fonts: !include common/display/fonts.yaml
```

## Behaviour and setup notes

- Display packages are reusable samples/templates. They work as-is in existing projects, but users should copy or override them when localizing fonts for their own project.
- Use Google Font where possible
- Id naming convention used FontName_SizeInPt_Weight
- Only add fonts that are going to be used in more than 1 project. For single project use add to the device file.

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `roboto_10_bold` | `size` | `10` |
| `roboto_15_bold` | `size` | `15` |
| `roboto_20_bold` | `size` | `20` |
| `roboto_25_bold` | `size` | `25` |
| `roboto_30_bold` | `size` | `30` |
| `roboto_40_bold` | `size` | `40` |
| `roboto_60_bold` | `size` | `60` |
| `roboto_70_bold` | `size` | `70` |
| `roboto_80_bold` | `size` | `80` |
| `roboto_120_bold` | `size` | `120` |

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

- [esphome.io — font.html](https://esphome.io/components/font.html)

[Module catalogue](module-catalogue)
