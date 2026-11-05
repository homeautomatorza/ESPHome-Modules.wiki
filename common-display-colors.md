# ESPHome Room Sensor with screen Tutorial

Defines reusable colour IDs for display layouts.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/display/colors.yaml)

## What it provides

- shared color definitions

Configured sections: `color`.

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  colors: !include common/display/colors.yaml
```

## Behaviour and setup notes

- Display packages are reusable samples/templates. They work as-is in existing projects, but users should copy or override them when localizing colors for their own project.
- Based on https://coolors.co naming.
- Only add colors that are going to be used in more than 1 project. For single project use add to the device file.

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

- [esphome.io — color.html](https://esphome.io/components/color.html)
- [coolors.co — coolors.co](https://coolors.co)

[Module catalogue](module-catalogue)
