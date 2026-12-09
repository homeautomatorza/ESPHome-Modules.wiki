# Espressif ESP32 C3 Super Mini v1

<img src="../../../.github/images/boards/esp32_c3_super_mini_cutout_v2.png" alt="ESP32-C3 Super Mini board with USB-C connector, BOOT and RESET buttons" width="200" align="left">

Configures the ESP32-C3 Super Mini platform, onboard status LED, I2C/UART/SPI buses and temperature diagnostics.

**Documentation status:** Approved for development-channel publication on 2026-12-09; validation scope is recorded below.

This is my favorite board to start any small project with. It is compact and versatile, with a good array of buses and enough flash and SRAM for most average projects.

In my opinion, it’s a bang-for-the-buck replacement for the ESP8266 and any entry-level ESP32. When this is not powerful enough, step up to the [ESP32 C6 Super Mini](boards-esp32-c6_super_mini).

<br clear="all">

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/boards/esp32/c3_super_mini.yaml)

## What it provides

- ESP32 board/platform configuration
- Status LED configuration
- I2C bus configuration
- UART bus configuration
- SPI bus configuration
- Sensor entities
- Text sensor entities

Named entities or controls in this file:

- Internal Temperature
- Internal Temperature (F)
- Board Model

Configured sections: `esp32`, `status_led`, `i2c`, `uart`, `spi`, `sensor`, `text_sensor`, `esphome`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  board: !include boards/esp32/c3_super_mini.yaml
```

## Hardware specifications

These are chip capabilities and the package’s expected board configuration.
Confirm the fitted chip and flash capacity on your exact Super Mini revision.
See the linked datasheet and ESPboards page for detailed specifications.

| Item | Specification |
| --- | --- |
| Chip | ESP32-C3; package originally documented for ESP32C3FN4 |
| CPU | Single-core 32-bit RISC-V, up to 160 MHz |
| Wi-Fi | 2.4 GHz, 802.11 b/g/n |
| Bluetooth | Bluetooth 5 LE |
| SRAM / ROM | 400 KB / 384 KB |
| Flash | Package configured for 4 MB |
| Chip interfaces | 1 I2C controller, 1 I2S controller, 2 UARTs; general-purpose SPI configured by this package |
| ADC | Two 12-bit SAR ADCs, up to six channels; availability and restrictions depend on the chip and board |
| Board diagnostics | Onboard LED and chip temperature sensor configured by this package |

## Setup notes

Check these assignments against the exact board revision. The runtime settings below show what the YAML actually configures.

- I2C uses GPIO9/GPIO10 to leave GPIO8 for the onboard status LED.

## GPIO mappings

These are the package's pin assignments and safe-to-use GPIOs left free by it. For the physical board
pinout, see [ESPboards — ESP32 C3 Super Mini](https://www.espboards.dev/esp32/esp32-c3-super-mini/).

| Function | GPIO | Notes |
| --- | --- | --- |
| Safe to use | `GPIO0` | Unassigned by this package; check that other included packages leave it free. |
| Safe to use | `GPIO1` | Unassigned by this package; check that other included packages leave it free. |
| Safe to use | `GPIO3` | Unassigned by this package; check that other included packages leave it free. |
| SPI clock | `GPIO4` | Hardware SPI clock. |
| SPI MISO | `GPIO5` | Hardware SPI input. |
| SPI MOSI | `GPIO6` | Hardware SPI output. |
| Status LED | `GPIO8` | Onboard LED; active low. |
| I2C SDA | `GPIO9` | Moved from GPIO8 to keep the onboard LED available for control. Also a BOOT/strapping pin; check connected devices’ reset-time loading. |
| I2C SCL | `GPIO10` | Moved from GPIO9 to accommodate SDA on GPIO9 and LED control on GPIO8. |
| UART RX | `GPIO20` | Package UART receive pin. |
| UART TX | `GPIO21` | Package UART transmit pin; matches the board's TX label. |

SPI chip-select pins are assigned by the connected device configuration.
Check pin conflicts and boot requirements before adding peripherals.

## Firmware and runtime settings

These settings come from the current YAML. **Configured** describes what the
package selects; it does not mean that every default has been physically tested.

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| `esp32` | Board profile | `esp32-c3-devkitm-1` | **configured** | Selects the build profile | Used for this Super Mini package. |
| `esp32` | Chip variant | `esp32c3` | **configured** | Targets the ESP32-C3 | Single board-package target. |
| `esp32` | Flash size | `4MB` | **configured** | Sets the firmware flash layout | Confirm the fitted board's flash capacity. |
| `esp32.framework` | Framework | `esp-idf` | **configured** | Selects the firmware framework | No framework version is pinned in the active YAML. |
| `sdkconfig_options` | Flash-size flag | `CONFIG_ESPTOOLPY_FLASHSIZE_4MB: y` | **configured** | Selects 4 MB flash in ESP-IDF | Matches the package flash-size setting. |
| `sdkconfig_options` | Wi-Fi station | `CONFIG_ENABLE_WIFI_STATION: y` | **configured** | Requests CHIP/Matter Wi-Fi station support | CHIP-specific option; its effect in this ESPHome build is unverified. |
| `sdkconfig_options` | Minimal mDNS | `CONFIG_USE_MINIMAL_MDNS: y` | **configured** | Requests CHIP/Matter’s minimal mDNS implementation | CHIP-specific option; its effect in this ESPHome build is unverified. |
| `status_led` | Polarity | `inverted: true` | **configured** | Drives the active-low onboard LED | GPIO assignment is listed above. |
| `i2c` | Scan | `true` | **configured** | Scans for I2C devices | Does not prove that every detected sensor works. |
| `uart` | Baud rate | `256000` | **configured** | Sets serial speed | Connected equipment must use matching settings. |
| `uart` | Parity / stop bits | `NONE` / `1` | **configured** | Sets serial framing | Connected equipment must use matching settings. |
| `spi` | Interface | `hardware` | **configured** | Uses the hardware SPI interface | Review shared pin use before adding peripherals. |
| Internal Temperature | Sensor platform | `internal_temperature` | **diagnostic** | Reports chip temperature | Disabled by default; this is not an ambient-temperature sensor. |
| Internal Temperature | Update interval | `${device_sampling_time}` | **configured** | Sets temperature sampling | Supply the substitution in the assembled device. |
| Internal Temperature (F) | Conversion | `°C × 9/5 + 32` | **diagnostic** | Publishes Fahrenheit | Template entity; disabled by default. |
| Internal Temperature (F) | Update interval | `${device_sampling_time}` | **configured** | Updates the converted reading | Uses the Celsius sensor's current state. |
| Board Model | Update interval | `never` | **constant** | Keeps board metadata static | Diagnostic entity; disabled by default. |
| `esphome.on_boot` | Priority / action | `-100` · `component.update` | **configured** | Publishes Board Model once after setup | Does not repeatedly poll constant metadata. |

## Validation

### Wi-Fi base configuration — PASS

Pascal approved the ESP32-C3 Super Mini board with its Wi-Fi base configuration as **hardware validated: PASS** on ESPHome `2026.12.0b2`, 2026-12-09. The physical board boots and runs, connects through Wi-Fi and the encrypted native API, and serves the web interface and base diagnostics, including Connected Channel. The C3 also passed the isolated firmware build on this ESPHome version.

This is the board/Wi-Fi base validation result. The validation configuration disabled unused buses and LEDs; it does not validate every optional package assignment. The later UART and constant-metadata changes retain the evidence boundaries described below.

### Earlier revisions and separate changes

UART TX was corrected from GPIO19 to GPIO21 on 2026-10-13. RX remains on
GPIO20. Configuration, compilation and physical UART validation of this change
have not been performed.

The current implementation publishes **Board Model** once after component
setup at boot, with `update_interval: never`. It does not use the device sampling
interval for constant metadata. The historical evidence below does not by
itself establish testing of this later change.

The following claims were retained from the earlier YAML header when it was shortened on 2026-10-13. They preserve the original versions and scope; they are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Basic validation device, 2026-08-02
- Validation status: Historical hardware validation; UART TX correction pending validation

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Check the exact board revision and the configured GPIO map before wiring. Recipe pin overrides do not validate the package defaults.

## Where to find and references

Component documentation and hardware references are maintained here. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — status_led.html](https://esphome.io/components/status_led.html)
- [esphome.io — i2c.html](https://esphome.io/components/i2c.html)
- [esphome.io — uart.html](https://esphome.io/components/uart.html)
- [esphome.io — spi.html](https://esphome.io/components/spi.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — internal_temperature.html](https://esphome.io/components/sensor/internal_temperature.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — template.html](https://esphome.io/components/text_sensor/template.html)
- [Espressif — ESP32-C3 datasheet](https://documentation.espressif.com/esp32-c3_datasheet_en.html)
- [CHIP/Matter — ESP32 configuration definitions](https://github.com/project-chip/connectedhomeip/blob/master/config/esp32/components/chip/Kconfig)
- [www.espboards.dev — reference](https://www.espboards.dev/esp32/esp32-c3-super-mini/)

[Module catalogue](module-catalogue)
