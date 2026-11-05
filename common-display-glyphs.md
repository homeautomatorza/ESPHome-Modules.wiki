# Commonly used glyphs from Material Icons for Lambdas

Defines the Material Design Icons font and selected glyphs for display lambdas.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/display/glyphs.yaml)

## What it provides

- shared font definitions

Configured sections: `font`.

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  glyphs: !include common/display/glyphs.yaml
```

## Behaviour and setup notes

- Display packages are reusable samples/templates. They work as-is in existing projects, but users should copy or override them when localizing glyphs/icons for their own project.
- Only use this file if you are going to use glyphs (icons) in a lambda.
- Only add glyphs that are going to be used in more than 1 project. For single project use add to the device file.
- Requires that the materialdesignicons-webfont.ttf font file be in the font folder.

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `icon_font_25` | `size` | `25` |
| `icon_font_25` | `file` | `fonts/materialdesignicons-webfont.ttf` |
| `icon_font_15` | `size` | `15` |
| `icon_font_15` | `file` | `fonts/materialdesignicons-webfont.ttf` |
| `icon_font_20` | `size` | `20` |
| `icon_font_20` | `file` | `fonts/materialdesignicons-webfont.ttf` |

## Validation

The runtime defines `icon_font_25` and `icon_font_15` using
`fonts/materialdesignicons-webfont.ttf`. Keep that font available at the path
expected by the device build. See [Font assets](fonts-index) for the
upstream repository pointer.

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
- [pictogrammers.com — reference](https://pictogrammers.com/library/mdi/)

[Module catalogue](module-catalogue)
