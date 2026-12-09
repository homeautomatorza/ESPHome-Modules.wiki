# SSD1306 72×40 OLED diagnostic pattern

Revision `2026.0.1`, approved for development-channel publication on 2026-12-09. A self-contained pattern test for the C3 Mini's onboard 0.42-inch OLED.

## Power and logic levels

| Field | Assessment |
| --- | --- |
| Hardware assessed | Integrated 0.42-inch OLED on the tested ESP32-C3 Mini, configured as SSD1306 72×40 at 0x3C |
| Supply voltage | Exact internal display supply not independently measured; use the board's normal power input |
| Recommended supply | Normal board power; no separate display supply connection assessed |
| Logic voltage | Board-internal GPIO5/GPIO6 I2C; display electrical limits not independently established |
| Level converter required? | Not applicable to this already-integrated board connection; Unknown for an external module |
| Conditions and cautions | This is not an external-module wiring guide. Confirm exact board/display variant before reusing the pin assignments. |
| Evidence | Physical visible-pattern confirmation on the integrated board, 2026-12-09; [ESPHome SSD1306 configuration](https://esphome.io/components/display/ssd1306/) |

## Configuration

```yaml
packages:
  board: !include boards/esp32/c3_oled_0_42_display.yaml
  oled: !include peripherals/display/ssd1306_0_42_oled_i2c.yaml
```

Paths assume a root-level device YAML. Requires `device_internal_name` and the board-owned `${device_internal_name}_i2c` bus. The display uses address 0x3C, contrast 100% and one-second refresh. No font download is required.

## Behaviour and validation

Four six-second pages repeat: blank, all pixels lit, border/crosshair with a central box, then an alternating 8×8 checkerboard. Pascal confirmed visible cycling patterns on ESPHome `2026.12.0b2`, 2026-12-09. Logs found 0x3C on SDA GPIO5/SCL GPIO6 and initialized the 72×40 model.

Display operations of 76 and 83 ms were logged at 50 kHz I2C. No visible malfunction was reported; no speed tuning was tested. Text/font rendering, pixel-perfect alignment and endurance are outside this result.
