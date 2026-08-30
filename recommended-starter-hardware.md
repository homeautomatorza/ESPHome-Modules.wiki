# Recommended Starter Hardware

You do not need a cupboard full of parts to start with ESPHome. A development
board, a data cable, a breadboard, and a few jumper wires are enough to flash a
device and learn the basics.

This page builds a small starter box around the projects in this framework. Buy
for the next project or two, not for every project you may build one day.

> [!TIP]
> If the budget allows, buy two of your chosen ESP32 board. A spare makes it much
> easier to tell whether a problem is in the wiring, the configuration, or the
> board itself.

## The Minimum

| Item | Minimum quantity | What to look for | Why it belongs in the box |
|---|---:|---|---|
| Supported ESP32 development board | 1 | Built-in USB, accessible GPIO pins, and an exact matching file under `boards/` | Runs ESPHome and connects the project to Wi-Fi |
| USB data cable | 1 | Correct connector for the board and confirmed data support | The first ESPHome installation normally happens over USB |
| Solderless breadboard | 1 | Full-size or half-size board with firm contacts | Lets you test wiring without soldering |
| Male-to-male jumper wires | 10 or more | Mixed colours and reasonable length | Connects a development board to the breadboard |
| Male-to-female jumper wires | 10 or more | Mixed colours and firm connectors | Connects a board to sensor modules with header pins |
| Female-to-female jumper wires | A few | Firm connectors | Useful when both modules already have header pins |
| Pin headers | 1 strip | Standard 2.54 mm breakaway header | Fits many development boards and sensor modules that arrive without pins |

ESPHome's first installation requires a physical connection, and a charging-only
USB cable will not work for programming. The
[ESPHome physical connection guide](https://esphome.io/guides/physical_device_connection/)
and Espressif's
[ESP32-C3 development-board guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c3/esp32-c3-devkitm-1/user_guide.html)
both call for a USB data cable.

## Choosing A First Board

Start with a development board that has:

- built-in USB for power and programming
- a board definition that matches the exact model
- enough exposed GPIO pins for the project
- pre-soldered headers if you do not have soldering tools yet
- a pinout diagram you can keep open while wiring

The framework includes several ESP32 and ESP8266 board packages under `boards/`.
For a first purchase, an ESP32-C3 development board is a good small Wi-Fi and
Bluetooth option. A larger ESP32 development board is easier to probe and wire
on a breadboard. Choose the board for the project rather than assuming every
ESP32 variant has the same pins or features.

> [!IMPORTANT]
> Match the board name printed on the product or module to the correct framework
> package. Similar-looking C3, C5, C6, S3, and classic ESP32 boards are not
> interchangeable.

## A Useful First Sensor Pair

Two I2C modules cover a practical first room sensor:

| Sensor | Measures | Framework package | Notes |
|---|---|---|---|
| AHT20 | Temperature and humidity | `sensors/i2c/aht2x_3x.yaml` | Check the module voltage and I2C address before wiring |
| BH1750 | Ambient light | `sensors/i2c/bh1750.yaml` | Simple I2C module for learning shared-bus wiring |

These are enough for the Room Sense Basic project. I2C also teaches one useful
pattern early: several compatible sensors can share the same SDA and SCL lines,
provided their addresses and voltage requirements do not conflict.

## Small Parts Worth Having

These parts are inexpensive and solve common breadboard problems:

| Part | Suggested starter quantity | Typical use |
|---|---:|---|
| 220 ohm or 330 ohm resistors | 10 | LED current limiting |
| 1 kilo-ohm resistors | 10 | General signal and transistor work |
| 4.7 kilo-ohm resistors | 10 | Common pull-up value, including many 1-Wire builds |
| 10 kilo-ohm resistors | 10 | Pull-up and pull-down circuits |
| 100 nF ceramic capacitors | 10 | Local decoupling and noise control |
| LEDs | 5 | Output and status tests |
| Momentary push buttons | 5 | Simple binary inputs |
| Heat-shrink tubing | Small mixed pack | Insulating soldered joints and wire splices |

Do not treat these values as universal. Use the component documentation and the
project wiring guide for the circuit you are building.

## Power

Use the development board's USB port for the first bench tests. It is the
simplest power path and avoids bypassing the board's regulator by mistake.
Espressif also recommends USB as the default supply for its development boards.

A known-good, safety-certified 5 V USB supply is useful once the project needs to
run away from the computer. Check the board and sensor voltage requirements
before connecting anything to `5V`, `VIN`, or `3V3`.

> [!WARNING]
> Never put mains voltage on a solderless breadboard. Mains-powered projects,
> exposed power supplies, and lithium battery charging need the correct rated
> hardware, enclosure, protection, and experience. They are not starter bench
> projects.

## Add Later, When A Project Needs It

- PIR motion sensor such as the HC-SR501
- DS18B20 waterproof temperature probe and its required pull-up resistor
- [logic-level converter](using-a-level-shifter) for mixed-voltage buses
- screw-terminal breakout boards
- JST connector leads and a suitable crimping system
- perfboard or prototype PCB for builds that have passed breadboard testing
- a small organiser with labels for modules, headers, and resistor values

## Do Not Buy Yet

Large mystery sensor kits often contain duplicates, obsolete modules, or parts
with poor documentation. Bare ESP modules also need more support hardware than a
development board. Buy specialised sensors, displays, relays, batteries, and
power supplies when a defined project needs them.

For the matching bench-tool list, see
[Recommended Starter Tools](https://github.com/homeautomatorza/ESPHome-Modules/wiki/recommended-starter-tools).

## Further Reading

- [ESPHome: Getting Started](https://esphome.io/install/getting-started/)
- [ESPHome: Physically Connecting to Your Device](https://esphome.io/guides/physical_device_connection/)
- [Espressif: ESP32-C3-DevKitM-1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c3/esp32-c3-devkitm-1/user_guide.html)
- [Adafruit: Breadboards for Beginners](https://learn.adafruit.com/breadboards-for-beginners)
