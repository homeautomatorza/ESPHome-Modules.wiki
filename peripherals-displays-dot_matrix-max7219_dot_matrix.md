# MAX7219 dot matrix runtime controller

Status: draft, in development. This module remains in the private workbench;
this page does not authorize publication. Version: `2026.0.1a`.

## Purpose and requirements

Provides a MAX7219 matrix display and local controls exposed through ESPHome's
encrypted native API and authenticated web server. Requires an SPI bus, the
framework web-server v3 package, `device_internal_name`, `dot_matrix_cs_pin`
and `dot_matrix_num_chips`. It supplies no font, time source or rendering lambda.
The device must add its renderer using `!extend` on
`${device_internal_name}_dot_matrix`.

## Power and logic levels

Assessed against 3.3 V ESP32 GPIO.

| Field | Value |
| --- | --- |
| Hardware assessed | Four-chip MAX7219 matrix reported by Pascal; exact module model/revision unknown |
| Supply voltage | Unknown for the exact module; not established by YAML |
| Recommended supply | Unknown pending module identification |
| Logic voltage | ESP32 output is 3.3 V; module input requirements and onboard translation unverified |
| Level converter required? | Unknown for the exact module and supply |
| Conditions and cautions | DIN is an input and connects to MOSI. Confirm grounding, power requirements and signal compatibility from the exact module schematic. Successful output does not prove electrical compatibility. |
| Evidence | Earlier HELLO! output confirmed by Pascal after correcting DIN from GPIO5 to GPIO6; exact-module electrical evidence not supplied |

## Configuration

The development module is not included in the public distribution. The
configuration below documents its interface; the include path is a placeholder
for a separately reviewed development copy, not a public package location.

Add the package, define its required substitutions, and provide a device-side
renderer. Font paths resolve from the file declaring the font. Keep separately
licensed font binaries out of public framework distribution.

```yaml
# Merge these into the existing device sections.
substitutions:
  dot_matrix_cs_pin: GPIO3
  dot_matrix_num_chips: "4"

packages:
  dot_matrix: !include <path-to-reviewed-development-module.yaml>

display:
  - id: !extend ${device_internal_name}_dot_matrix
    lambda: |-
      it.print(0, 0, id(digit_font),
          id(${device_internal_name}_dot_matrix_text).state.c_str());
```

Replace the include placeholder with the reviewed module location. The sample
requires a device-defined `digit_font`; it renders Text only. Implement all
mode choices in the device renderer, as Mini Rack does.

## Runtime controls

| Entity | Values and initial setting |
| --- | --- |
| Dot Matrix Brightness | 0–15, initially 15 |
| Dot Matrix Scrolling | On/off, initially on |
| Dot Matrix Scroll Step Time | 10–2000 ms per pixel step, initially 250; larger values scroll more slowly |
| Dot Matrix Scroll Start Delay | 0–60000 ms, initially 1000 |
| Dot Matrix Scroll End Dwell | 0–60000 ms, initially 1000; applies in Stop at end mode |
| Dot Matrix Scroll Mode | Continuous / Stop at end, initially Continuous |
| Dot Matrix Display Mode | Text / Time / Graphic, initially Text |
| Dot Matrix Text | Up to 128 characters; advertised pattern is printable ASCII; initially HELLO! |

Controls restore their last saved values across reboot. Changes are applied
locally through one restartable script after a 1 ms delay, allowing optimistic
entity state publication to finish first. The module sets brightness and
scrolling through the driver's runtime methods and requests a redraw. Late boot
reapplies restored values. The device refreshes every 500 ms.

Time mode temporarily disables scrolling without changing the stored scrolling
switch. Other modes use the scrolling controls; content that fits does not
scroll. Initial defaults apply only where there is no saved value. Persistence
uses ESPHome's normal deferred preference writes; immediate power loss can
precede saving a recent change.

The Mini Rack renderer uses editable text, a 24-hour HH:MM clock (or --:-- until
time is valid), and a device-defined check-mark test graphic. The latest device
renderer centers the clock on both axes and Text mode vertically while
retaining its left edge for scrolling. Graphics are
selected/rendered in device code; this version has no arbitrary image upload.
Changing fonts, artwork or mode options requires new firmware.

## Validation and limitations

The Mini Rack runtime-control revision `2026.0.1a` passed workbench and Desktop
configuration validation with ESPHome `2026.9.1`, then Desktop compilation with
ESPHome `2026.10.0b4`. On 2026-10-16 Pascal confirmed that it was all working.
This is an overall device confirmation; individual test results and duration
were not supplied separately. See the Mini Rack project validation record.
Electrical compatibility and long-term stability remain unestablished. Later
clock/text alignment edits are synced to Desktop but have not received a fresh
compile or separate visual confirmation; the prior pass does not cover those
layout changes.

No Home Assistant helpers, automations, dashboards or services are created by
this module. Pascal's overall working confirmation covers the deployed runtime-control
revision; separate HA entity, time synchronization and persistence observations
were not supplied. Earlier logs showed an unsynchronized clock.

## References

- [ESPHome MAX7219 display](https://esphome.io/components/display/max7219digit/)
- [ESPHome package extension](https://esphome.io/components/packages/#extend)
- [Template text](https://esphome.io/components/text/template/)
- [Template select](https://esphome.io/components/select/template/)
- [Power and logic levels standard](power-and-logic-levels)
