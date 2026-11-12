# Room Sense Plus C6 Alt Recipe

Approved project version **2026.0.0**, 2026-11-12.

This recipe combines ESP32-C6 Super Mini, SHT40 temperature/humidity,
VEML7700 illuminance and SGP40 VOC Index with its relative-baseline description.

[Full project guide](recipes-projects-room_sense-plus_c6-README) · [Validation](recipes-projects-room_sense-plus_c6-documents-validation) ·
[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/recipes/projects/room_sense/plus_c6/esphome_room_sense_plus_c6_alternate.yaml)

SDA is GPIO14 and SCL is GPIO18. The shared bus uses addresses `0x44`, `0x10`
and `0x59`. Reporting is every 30 seconds; SGP40 uses SHT40 Celsius temperature
and humidity compensation. UART, SPI and the GPIO15 status LED are removed;
the board's RGB LED and core diagnostics remain.

The recipe requires ESPHome `2026.10.0` or newer and the framework package tree.
It retains Wi-Fi, authenticated web access and the encrypted native API. Supply
real credentials through the ignored root `secrets.yaml`.

Pascal observed the three sensors and VOC description in the web server and
Home Assistant on `2026.11.0b3`. See the validation page for scope and limits.
