# Module Catalogue

This catalogue reflects the current `dev` branch. A file appearing here means it
is available for review; it does not mean that every feature has been tested on
hardware. Read the YAML header before using a module.

## Boards

[Browse all board packages](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/boards).

### ESP32

- ESP32-C3: Basic, Espressif C3 Mini, MaTouch 3.5, OLED 0.42, and Super Mini
- ESP32-C5: FireBeetle 2
- ESP32-C6: FireBeetle 2 and Super Mini
- Classic ESP32: D1 Mini, FireBeetle 2 ESP32-E variants, FireBeetle v4, and NodeMCU ESP32S
- ESP32-P4: FireBeetle 2 AI Vision with hosted ESP32-C6 networking
- ESP32-S2: Generic S2 and Lolin S2 Mini
- ESP32-S3: FireBeetle 2, Super Mini, and generic N16R8
- Specialist boards: HAZA Weather Station v1, Open Green Energy Weather Station v4, and WT32-ETH01

The ESP32-C3 Super Mini has current Room Sense Basic hardware evidence. The
FireBeetle 2 ESP32-P4 AI Vision board has beta evidence for core, network,
PSRAM, hosted C6 Wi-Fi, web, and onboard PDM microphone bring-up. Check their
headers for limits and dates.

### ESP8266

- D1 Mini
- D1 Mini Pro

These packages have config and compile history, but their headers record that a
current hardware retest is still needed.

## Common Packages

[Browse common packages](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/common).

- `core/`: shared settings, secret includes, and sun data
- `network/`: Wi-Fi, dynamic or fixed IP, web server, Bluetooth, Ethernet, and network secret includes
- `time/`: Home Assistant and SNTP time sources
- `display/`: shared colours, fonts, and glyphs

Wi-Fi, fixed-IP Wi-Fi, web server, and Home Assistant time packages carry
current Room Sense Basic hardware evidence. Other common packages retain their
own status in their headers.

## Peripherals

[Browse peripheral packages](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/peripherals).

The current display group contains DFRobot GDI packages for 0.96, 2.0, 2.8, and
3.5 inch displays. Their headers currently mark hardware validation as pending.

## Sensors

[Browse sensor packages](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/sensors).

| Interface | Available packages |
|---|---|
| Analogue | pH, TDS, SparkFun anemometer, rain gauge, and wind vane |
| Binary | HC-SR501 PIR, TTP223 touch, and XKC-Y25-T12V liquid level |
| Bluetooth | Mopeka Pro Check |
| I2C | AHT20/30, AS3935, BH1750, BME280, BME680, CCS811, ENS160, LTR390, MPU6050, SGP30, SGP40, SHT40, and SPS30 |
| 1-Wire | DS18B20 |
| UART | HLK-LD2410C minimal presence sensor |

Current hardware evidence is recorded for AHT20/30, BH1750, SPS30, HC-SR501,
XKC-Y25-T12V, and the minimal HLK-LD2410C package. Evidence applies to the
specific module revision and setup described in each header.

## Recipes

- [Boilerplates](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/recipes/boilerplates)
- [Samples](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/recipes/samples)
- [Cookbook projects](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/recipes/projects)

Room Sense currently has the strongest public hardware evidence across its
documented variants. Weather Sense remains beta, Hydro Sense is still being
defined, and individual recipe pages carry the authoritative status.

See [Validation](validation) before interpreting any catalogue status.
