# Home Assistant Time Component

Provides a time source synchronised through Home Assistant.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/time/home_assistant.yaml)

## What it provides

- time source configuration

Configured sections: `time`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  ha-time: !include common/time/home_assistant.yaml
```

## Behaviour and setup notes

- Uses the Home Assistant timezone by default.
- Add an explicit timezone only in a device file that must intentionally differ from the Home Assistant server timezone.

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Basic validation device, 2026-08-02
- Validation status: Hardware validated

Read [Validation](validation) before treating an entry as tested hardware.

## Alternatives

Compare [sntp](common-time-sntp). It uses a different package or hardware configuration; review its requirements rather than treating it as a drop-in replacement.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/time/index.html)
- [esphome.io — homeassistant.html](https://esphome.io/components/time/homeassistant.html)

[Module catalogue](module-catalogue)
