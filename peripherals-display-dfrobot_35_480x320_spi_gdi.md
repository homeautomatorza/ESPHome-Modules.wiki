# DFRobot GDI 3.5INCH IPS LCD 480x320 TOUCH DISPLAY WITH MICROSD SLOT

Configures the DFRobot GDI 3.5INCH IPS LCD 480x320 TOUCH display WITH MICROSD SLOT and its backlight control. The device supplies the connection pins and display content.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/peripherals/display/dfrobot_35_480x320_spi_gdi.yaml)

## What it provides

- ESPHome project-level options
- display configuration
- output entities
- light entities

Named entities or controls in this file:

- Display Backlight

Configured sections: `esphome`, `display`, `output`, `light`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Exact breakout/module and revision not identified by this package. |
| Supply voltage | Unknown — verify the module input, not only the chip supply. |
| Recommended supply | Unknown — establish the module requirements first. |
| Logic voltage | Unknown — module connector levels have not been verified. |
| Level converter required? | Unknown |
| Conditions and cautions | Identify the exact hardware and check its schematic before wiring. |
| Evidence | Hardware-specific electrical evidence not established. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `backlight_pin` | Not defined here |
| `cs_pin` | Not defined here |
| `dc_pin` | Not defined here |
| `device_internal_name` | Not defined here |
| `reset_pin` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
    display: !include
      file: peripherals/display/dfrobot_35_480x320_spi_gdi.yaml
      vars:
          cs_pin: GPIOXX
          dc_pin: GPIOXX
          reset_pin: GPIOXX
          backlight_pin: GPIOXX
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_backlight` | `platform` | `monochromatic` |
| `${device_internal_name}_backlight_pwm` | `platform` | `ledc` |
| `${device_internal_name}_backlight_pwm` | `pin` | `${backlight_pin}` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.6.0 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Not yet
- Validation status: Needs validation

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Match the display model, SPI bus and supplied control pins to the actual wiring. Check board LED/backlight pin conflicts before including this package.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — esphome.html](https://esphome.io/components/esphome.html)
- [esphome.io — index.html](https://esphome.io/components/display/index.html)
- [esphome.io — ili9xxx.html](https://esphome.io/components/display/ili9xxx.html)
- [esphome.io — index.html](https://esphome.io/components/output/index.html)
- [esphome.io — ledc.html](https://esphome.io/components/output/ledc.html)
- [esphome.io — index.html](https://esphome.io/components/light/index.html)
- [esphome.io — monochromatic.html](https://esphome.io/components/light/monochromatic.html)

[Module catalogue](module-catalogue)
