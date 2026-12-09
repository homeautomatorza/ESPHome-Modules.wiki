# Espressif ESP32 S3 Super Mini v1

<img src="../../../.github/images/boards/esp32_s3_super_mini_cutout.png" alt="ESP32-S3 Super Mini board angled with its USB-C connector toward the upper right" width="200" align="left">

Configures the ESP32-S3 Super Mini platform, RGB light, buses, memory settings and MCU temperature diagnostics.

**Documentation status:** Approved for development-channel publication on 2026-12-09; validation scope is recorded below.

<br clear="all">

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/boards/esp32/s3_super_mini.yaml)

## What it provides

- ESP32 board/platform configuration
- light entities
- I2C bus configuration
- UART bus configuration
- SPI bus configuration
- sensor entities

Named entities or controls in this file:

- Onboard RGB LED
- Internal Temperature
- Internal Temperature Temperature (F)

Configured sections: `esp32`, `light`, `psram`, `i2c`, `uart`, `spi`, `sensor`.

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
  board: !include boards/esp32/s3_super_mini.yaml
```

## Hardware specifications

These specification notes were retained from the earlier package header. They require review against the exact fitted board; chip capabilities do not establish firmware support or physical validation.

- ESP32-S3 (QFN56) revision v0.2
- Dual-core Xtensa® LX7, 240MHz max CPU frequency
- 2.4 GHz Wi-Fi (802.11 b/g/n)
- Bluetooth (LE) 5 module
- 512 KB SRAM
- 2 MB embedded PSRAM (AP Memory 3.3 V)
- 384 KB ROM
- 4 MB embedded Flash (XMC)
- 1 × I2C
- 1 x SPI
- 2 x UART
- 4 × 12-bit SAR ADC
- 1 x LED
- 1 x RGB LED
- 1 x Internal Temperature Sensor

See the [ESP32-S3 datasheet](https://documentation.espressif.com/esp32-s3_datasheet_en.html) for chip specifications.

## Setup notes

These setup notes require review against the exact board revision. The runtime settings below show what the YAML actually configures.

- See the ESPBoards reference for all pin definitions.
- UART bus0 uses GPIO 35 TX and GPIO 48 RX.
- The balance of the pins are at the bottom and are pogo type.
- Includes a battery charging port.
- Recorded device hardware evidence uses GPIO48 RGB and disabled I2C/UART/SPI.
- Onboard RGB LED uses GPIO48; the earlier GPIO8 entry was a typo.
- UART RX also uses GPIO48; retain recipe bus overrides for that LED.

## GPIO mappings

These are the package’s assignments. Check other included packages for conflicts; use the hardware references below for the physical board pinout.

| Function | GPIO | Notes |
| --- | --- | --- |
| SPI MOSI | `GPIO5` | Configured by this package. |
| SPI MISO | `GPIO6` | Configured by this package. |
| SPI clock | `GPIO7` | Configured by this package. |
| I2C SDA | `GPIO9` | Configured by this package. |
| I2C SCL | `GPIO10` | Configured by this package. |
| UART TX | `GPIO35` | Configured by this package. |
| UART RX | `GPIO48` | Shared by RGB LED and UART RX; override RX or omit the conflicting bus. |
| Onboard RGB LED | `GPIO48` | Shared by RGB LED and UART RX; override RX or omit the conflicting bus. |

## Firmware and runtime settings

These settings come from the current YAML. **Configured** describes what the package selects; it does not establish physical validation.

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| `esp32` | Board profile | `esp32-s3-devkitc-1` | **configured** | Selects the build profile | Match the fitted hardware. |
| `esp32` | Chip variant | `esp32s3` | **configured** | Selects the target chip | Match the fitted hardware. |
| `esp32` | Flash size | `4MB` | **configured** | Sets the firmware flash layout | Match the fitted hardware. |
| `esp32.framework` | Framework | `esp-idf` | **configured** | Selects the firmware framework | No framework version is pinned. |
| `sdkconfig_options` | CONFIG_ESPTOOLPY_FLASHSIZE_4MB | `CONFIG_ESPTOOLPY_FLASHSIZE_4MB: y` | **configured** | Sets the ESP-IDF flash-size option | Build setting; not hardware validation. |
| `sdkconfig_options` | CONFIG_OPENTHREAD_ENABLED | `CONFIG_OPENTHREAD_ENABLED: n` | **configured** | Requests Thread to be disabled | Build setting; not hardware validation. |
| `sdkconfig_options` | CONFIG_ENABLE_WIFI_STATION | `CONFIG_ENABLE_WIFI_STATION: y` | **configured** | Requests CHIP/Matter Wi-Fi station support | CHIP-specific option; effect in this ESPHome build unverified. |
| `sdkconfig_options` | CONFIG_USE_MINIMAL_MDNS | `CONFIG_USE_MINIMAL_MDNS: y` | **configured** | Requests CHIP/Matter minimal mDNS | CHIP-specific option; effect in this ESPHome build unverified. |
| `i2c` | scan | `true` | **configured** | Scans for I2C devices | Pin assignments are listed above. |
| `uart` | baud_rate | `256000` | **configured** | Sets serial speed | Pin assignments are listed above. |
| `uart` | parity | `NONE` | **configured** | Sets serial parity | Pin assignments are listed above. |
| `uart` | stop_bits | `1` | **configured** | Sets serial stop bits | Pin assignments are listed above. |
| `spi` | interface | `hardware` | **configured** | Selects the SPI implementation | Pin assignments are listed above. |
| `psram` | mode | `quad` | **configured** | Selects PSRAM mode |  |
| `psram` | speed | `40MHz` | **configured** | Sets PSRAM clock |  |
| `psram` | ignore_not_found | `true` | **configured** | Allows boot without detected PSRAM |  |
| Onboard RGB LED | platform | `esp32_rmt_led_strip` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | channel_colors | `GRB` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | num_leds | `1` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | restore_mode | `ALWAYS_OFF` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | chipset | `ws2812` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | disabled_by_default | `true` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Internal Temperature | Sensor platform | `internal_temperature` | **diagnostic** | Reports chip temperature | Chip temperature is not ambient temperature. |
| Internal Temperature | update_interval | `${device_sampling_time}` | **configured** | Sets sampling interval |  |
| Internal Temperature | disabled_by_default | `true` | **configured** | Sets initial entity availability |  |
| Internal Temperature Temperature (F) | Sensor platform | `template` | **diagnostic** | Publishes Fahrenheit | Conversion: °C × 9/5 + 32. |
| Internal Temperature Temperature (F) | update_interval | `${device_sampling_time}` | **configured** | Sets sampling interval |  |
| Internal Temperature Temperature (F) | disabled_by_default | `true` | **configured** | Sets initial entity availability |  |

## Validation

### Wi-Fi base configuration — PASS on ESPHome 2026.12.0b2

The ESP32-S3 Super Mini Wi-Fi base configuration passed physical boot, Wi-Fi and web-interface checks on 2026-12-09, tested by Pascal. The serial log identifies an ESP32-S3 rev0.2, successful setup, Wi-Fi association and 2048 KB PSRAM available. The matching S3 web screenshot shows channel 6 and live signal diagnostics. The isolated S3 firmware build also passed on this ESPHome version. PSRAM detection is recorded separately from memory stress testing.

Diagnostic follow-up: the initial screenshot shows 59.9°C and 150.6°F, whereas 59.9°C converts to 139.8°F. The template formula is correct and both sensors poll independently; different sample times are possible, but the startup log does not establish the cause. Check later aligned readings before closing this follow-up. The encrypted API initialized, but the supplied log has no client handshake and the screenshot's Status is off, so an API-client connection is not claimed here.

The Wi-Fi/web base pass is separate from this diagnostic follow-up. Unused LEDs and expansion buses were disabled; their separate history below is preserved.

### Earlier validation history

These claims were retained from the earlier YAML header when it was shortened on 2026-10-13. They preserve the original versions and scope; they are historical evidence, not a new validation run.

- Minimum ESPHome: Not established
- Recommended ESPHome: ESPHome 2026.9.1 (tested recipe baseline)
- Config validated: ESPHome 2026.9.1, tested device configuration, 2026-10-03
- Compile validated: ESPHome 2026.9.1, tested device configuration, 2026-10-03
- Hardware validated: Full board testing confirmed by Pascal, 2026-10-07; Wi-Fi, web, OTA, HA API and RGB previously demonstrated
- Validation status: Hardware validated per Pascal; RGB GPIO48 corrected. Recorded tested device configuration removes I2C/UART/SPI.
- Evidence: Pascal hardware confirmation, 2026-10-07; device bring-up, 2026-10-03

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Check the exact board revision and the configured GPIO map before wiring. Recipe pin overrides do not validate the package defaults.
- The RGB LED and default UART RX both use GPIO48. Change the RX assignment or omit the conflicting bus before using the LED.

## Where to find and references

Component documentation and hardware references are maintained here. Check the exact model or revision; availability and supplier stock have not been checked.

- [www.espboards.dev — reference](https://www.espboards.dev/esp32/esp32-s3-super-mini/)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — index.html](https://esphome.io/components/light/index.html)
- [esphome.io — esp32_rmt_led_strip.html](https://esphome.io/components/light/esp32_rmt_led_strip.html)
- [esphome.io — i2c.html](https://esphome.io/components/i2c.html)
- [esphome.io — uart.html](https://esphome.io/components/uart.html)
- [esphome.io — spi.html](https://esphome.io/components/spi.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — internal_temperature.html](https://esphome.io/components/sensor/internal_temperature.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

- [CHIP/Matter — ESP32 configuration definitions](https://github.com/project-chip/connectedhomeip/blob/master/config/esp32/components/chip/Kconfig)

[Module catalogue](module-catalogue)
