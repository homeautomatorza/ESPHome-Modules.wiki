# Module Catalogue

This catalogue reflects the current `dev` branch. A file appearing here means it
is available for review; it does not mean that every feature has been tested on
hardware. Read the YAML header before using a module.

## Boards

[Browse all board packages](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/boards).

### Packages with recorded hardware evidence

| Board | Evidence and limits |
| --- | --- |
| ESP32-C3 Basic | SmartPad platform, OTA, API, logs and web smoke test; relay and metering function tests remain pending. |
| ESP32-C3 Super Mini | Room Sense Basic hardware validation. |
| ESP32-C5 FireBeetle 2 | Bare-board bring-up; external I2C, SPI and UART devices remain untested. |
| ESP32-C6 Super Mini | Room Sense hardware stack; recipes override UART pins and do not establish default SPI operation. |
| ESP32-S3 Super Mini | Hardware testing confirmed by Pascal, 2026-10-07; RGB LED GPIO48 confirmed; earlier GPIO8 entry corrected. Sunsynk recipe disables buses. |
| ESP32-P4 FireBeetle 2 AI Vision | Beta core, PSRAM, hosted C6 networking and onboard microphone evidence; see header limitations. |
| HAZA Weather Station v1 | Partial Weather Sense Basic hardware evidence; corrected LTR390 and battery calibration remain pending. |

Other boards awaiting hardware validation or a current retest are held in the
private validation workspace. ESP8266 board packages currently require retesting.
Their config/compile history does not establish current hardware compatibility.

Read the [Board Header Template](board-header-template) for the evidence fields
and each package header for its actual versions, dates and test scope.

## Common Packages

[Browse common packages](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/common).

- `core/`: shared settings, secret includes, and sun data
- `network/`: Wi-Fi, dynamic or fixed IP, web server, Bluetooth, Ethernet, and network secret includes
- `time/`: Home Assistant and SNTP time sources
- `display/`: shared colours, fonts, and glyphs
- `addons/`: optional capabilities explicitly included by a project; see the
  [Addons index](addons) for availability and development status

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
| I2C | AHT20/30, AS3935, BH1750, BME280, BME680, CCS811, ENS160, LTR390, MPU6050, SGP30, [SGP40](sensors-i2c-sgp40), SHT40, SPS30, and [VEML7700](sensors-i2c-veml7700) |
| 1-Wire | DS18B20 |
| UART | HLK-LD2410C minimal presence sensor |
| Ultrasonic | AJ-SR04M waterproof ultrasonic distance |

Current hardware evidence is recorded for AHT20/30, BH1750, SPS30, HC-SR501,
XKC-Y25-T12V, and the minimal HLK-LD2410C package. AJ-SR04M is a fresh beta
module with config and compile evidence, pending hardware evidence. Evidence
applies to the specific module revision and setup described in each header.

## Recipes

- [Boilerplates](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/recipes/boilerplates)
- [Samples](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/recipes/samples)
- [Cookbook projects](https://github.com/homeautomatorza/ESPHome-Modules/tree/dev/recipes/projects)

Room Sense currently has the strongest public hardware evidence across its
documented variants. Weather Sense remains beta, Hydro Sense is still being
defined, and individual recipe pages carry the authoritative status.

See [Validation](validation) before interpreting any catalogue status.

## YAML explainers

The wiki mirrors the configuration folders. Each YAML has a matching explainer;
new pages remain drafts until reviewed.

- [Boards](boards-index)
- [Common](common-index)
- [Fonts](fonts-index)
- [Peripherals](peripherals-index)
- [Sensors](sensors-index)
- [Recipes](recipes-index)
