# Super Mini ESP32-C6 v1.0

<img src="../../../.github/images/boards/esp32_c6_super_mini_cutout.png" alt="Purple ESP32-C6 Super Mini board, angled with its USB-C connector toward the upper right" width="200" align="left">

Configures the ESP32-C6 Super Mini platform, RGB light, buses and MCU temperature diagnostics.

**Documentation status:** Approved for development-channel publication on 2026-12-09; validation scope is recorded below.

<br clear="all">

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/boards/esp32/c6_super_mini.yaml)

## What it provides

- ESP32 board/platform configuration
- status LED configuration
- light entities
- I2C bus configuration
- UART bus configuration
- SPI bus configuration
- sensor entities

Named entities or controls in this file:

- Onboard RGB LED
- Internal Temperature
- Internal Temperature (F)

Configured sections: `esp32`, `status_led`, `light`, `i2c`, `uart`, `spi`, `sensor`.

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
  board: !include boards/esp32/c6_super_mini.yaml
```

## Hardware specifications

These specification notes were retained from the earlier package header. They require review against the exact fitted board; chip capabilities do not establish firmware support or physical validation.

- ESP32-C6FH4 RISC-V 32-bit Single Core (160MHz)
- 2.4 GHz Wi­Fi (802.11 ax b/g/n) and Bluetooth 5.3 module
- Zigbee 3.0/Thread 1.3 @ 250 Kbps
- 4 MB flash
- 512 KB high-performance SRAM and 16 KB low-power SRAM
- 320 KB ROM
- 2 × I2C
- 1 × I2S
- 3 x SPI
- 2 x UART
- One 12-bit SAR ADC, up to seven channels (chip capability)
- 1 x LED
- 1 x Internal Temperature Sensor

See the [ESP32-C6 datasheet](https://documentation.espressif.com/esp32-c6_datasheet_en.html) for chip specifications.

## Setup notes

These setup notes require review against the exact board revision. The runtime settings below show what the YAML actually configures.

- Warning, this board does not use standard I2C and UART GPIO due to LED conflict!

## GPIO mappings

These are the package’s assignments. Check other included packages for conflicts; use the hardware references below for the physical board pinout.

| Function | GPIO | Notes |
| --- | --- | --- |
| SPI clock | `GPIO5` | Configured by this package. |
| SPI MISO | `GPIO6` | Configured by this package. |
| SPI MOSI | `GPIO7` | Configured by this package. |
| Onboard RGB LED | `GPIO8` | Configured LED data pin. |
| I2C SDA | `GPIO14` | Configured by this package. |
| Status LED | `GPIO15` | Active high. |
| I2C SCL | `GPIO18` | Configured by this package. |
| UART TX | `GPIO19` | Configured by this package. |
| UART RX | `GPIO20` | Configured by this package. |

## Firmware and runtime settings

These settings come from the current YAML. **Configured** describes what the package selects; it does not establish physical validation.

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| `esp32` | Board profile | `esp32-c6-devkitc-1` | **configured** | Selects the build profile | Match the fitted hardware. |
| `esp32` | Chip variant | `esp32c6` | **configured** | Selects the target chip | Match the fitted hardware. |
| `esp32` | Flash size | `4MB` | **configured** | Sets the firmware flash layout | Match the fitted hardware. |
| `esp32.framework` | Framework | `esp-idf` | **configured** | Selects the firmware framework | No framework version is pinned. |
| `sdkconfig_options` | CONFIG_ESPTOOLPY_FLASHSIZE_4MB | `CONFIG_ESPTOOLPY_FLASHSIZE_4MB: y` | **configured** | Sets the ESP-IDF flash-size option | Build setting; not hardware validation. |
| `sdkconfig_options` | CONFIG_OPENTHREAD_ENABLED | `CONFIG_OPENTHREAD_ENABLED: n` | **configured** | Requests Thread to be disabled | Build setting; not hardware validation. |
| `sdkconfig_options` | CONFIG_ENABLE_WIFI_STATION | `CONFIG_ENABLE_WIFI_STATION: y` | **configured** | Requests CHIP/Matter Wi-Fi station support | CHIP-specific option; effect in this ESPHome build unverified. |
| `sdkconfig_options` | CONFIG_USE_MINIMAL_MDNS | `CONFIG_USE_MINIMAL_MDNS: y` | **configured** | Requests CHIP/Matter minimal mDNS | CHIP-specific option; effect in this ESPHome build unverified. |
| `i2c` | scan | `true` | **configured** | Scans for I2C devices | Pin assignments are listed above. |
| `uart` | baud_rate | `9600` | **configured** | Sets serial speed | Pin assignments are listed above. |
| `uart` | parity | `NONE` | **configured** | Sets serial parity | Pin assignments are listed above. |
| `uart` | stop_bits | `1` | **configured** | Sets serial stop bits | Pin assignments are listed above. |
| `spi` | interface | `hardware` | **configured** | Selects the SPI implementation | Pin assignments are listed above. |
| `status_led` | Polarity | `inverted: false` | **configured** | Sets onboard LED polarity | Pin assignment is listed above. |
| Onboard RGB LED | platform | `esp32_rmt_led_strip` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | channel_colors | `GRB` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | num_leds | `1` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | restore_mode | `ALWAYS_OFF` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | chipset | `ws2812` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Onboard RGB LED | disabled_by_default | `true` | **configured** | Configures the onboard RGB light | Pin assignment is listed above. |
| Internal Temperature | Sensor platform | `internal_temperature` | **diagnostic** | Reports chip temperature | Chip temperature is not ambient temperature. |
| Internal Temperature | update_interval | `${device_sampling_time}` | **configured** | Sets sampling interval |  |
| Internal Temperature | disabled_by_default | `true` | **configured** | Sets initial entity availability |  |
| Internal Temperature (F) | Sensor platform | `template` | **diagnostic** | Publishes Fahrenheit | Conversion: °C × 9/5 + 32. |
| Internal Temperature (F) | update_interval | `${device_sampling_time}` | **configured** | Sets sampling interval |  |
| Internal Temperature (F) | disabled_by_default | `true` | **configured** | Sets initial entity availability |  |

## Validation

### Wi-Fi base configuration — PASS on ESPHome 2026.12.0b2

The ESP32-C6 Super Mini Wi-Fi base configuration passed physical validation on 2026-12-09, tested by Pascal. The serial log identifies an ESP32-C6 rev0.2, successful setup and a Wi-Fi connection. The matching C6 web screenshot shows live diagnostics, channel 6, signal −62 dBm, online status, internal temperature and approximately ten minutes of uptime. The isolated C6 firmware build also passed on this ESPHome version.

This is a hardware-validation pass for the board with the Wi-Fi base configuration. Unused LEDs, I2C, UART and SPI were disabled in the test device. Their separate validation history below is preserved.

### Earlier validation history

These claims were retained from the earlier YAML header when it was shortened on 2026-10-13. They preserve the original versions and scope; they are historical evidence, not a new validation run.

- Minimum ESPHome: Not established
- Recommended ESPHome: Not established; select a version after validation
- Config validated: ESPHome 2026.7.3, Room Sense Max, 2026-08-17
- Compile validated: ESPHome 2026.7.3 and 2026.7.4, Room Sense Max, 2026-08-17
- Hardware validated: Room Sense Max serial/OTA upload, logs, web and sensor stack, 2026-08-17
- Validation status: Hardware validated in recipe stack; UART pin overrides used; default SPI not proven
- Evidence: recipes/projects/room_sense/max/documents/validation.md

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Check the exact board revision and the configured GPIO map before wiring. Recipe pin overrides do not validate the package defaults.

## Where to find and references

Component documentation and hardware references are maintained here. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — status_led.html](https://esphome.io/components/status_led.html)
- [esphome.io — index.html](https://esphome.io/components/light/index.html)
- [esphome.io — esp32_rmt_led_strip.html](https://esphome.io/components/light/esp32_rmt_led_strip.html)
- [esphome.io — i2c.html](https://esphome.io/components/i2c.html)
- [esphome.io — uart.html](https://esphome.io/components/uart.html)
- [esphome.io — spi.html](https://esphome.io/components/spi.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — internal_temperature.html](https://esphome.io/components/sensor/internal_temperature.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)
- [www.espboards.dev — reference](https://www.espboards.dev/esp32/esp32-c6-super-mini/)

- [CHIP/Matter — ESP32 configuration definitions](https://github.com/project-chip/connectedhomeip/blob/master/config/esp32/components/chip/Kconfig)

[Module catalogue](module-catalogue)
