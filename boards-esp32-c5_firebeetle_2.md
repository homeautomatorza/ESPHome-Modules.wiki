# DFRobot FireBeetle 2 ESP32-C5 v1.0

<img src="../../../.github/images/boards/firebeetle_2_esp32_c5_cutout.png" alt="DFRobot FireBeetle 2 ESP32-C5 board with USB-C and battery connectors toward the upper right" width="200" align="left">

Configures the FireBeetle 2 ESP32-C5 platform, buses, onboard LED and MCU temperature diagnostics.

**Documentation status:** Approved for development-channel publication on 2026-12-09; validation scope is recorded below.

<br clear="all">

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/boards/esp32/c5_firebeetle_2.yaml)

## What it provides

- ESP32 board/platform configuration
- status LED configuration
- I2C bus configuration
- UART bus configuration
- SPI bus configuration
- sensor entities

Named entities or controls in this file:

- Internal Temperature
- Internal Temperature (F)

Configured sections: `esp32`, `status_led`, `i2c`, `uart`, `spi`, `sensor`.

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
  board: !include boards/esp32/c5_firebeetle_2.yaml
```

## Hardware specifications

These specification notes were retained from the earlier package header. They require review against the exact fitted board; chip capabilities do not establish firmware support or physical validation.

- ESP32-C5 RISC-V single-core processor
- 240 MHz CPU
- 4 MB flash
- 2.4 GHz and 5 GHz Wi-Fi
- Bluetooth 5 hardware capability
- IEEE 802.15.4 hardware capability for Thread/Zigbee
- 1 x onboard LED

### Board reference notes

Earlier header notes, separate from the configured GPIO mappings below:

- BOOT: GPIO28
- 3V3_C control: GPIO0
- Battery voltage detection: GPIO1

## Setup notes

These setup notes require review against the exact board revision. The runtime settings below show what the YAML actually configures.

- No matching ESPHome board id is used yet. This package uses the generic ESP32-C5 variant until a suitable board alias is available.
- The onboard LED shares GPIO15 with the DFRobot GDI LCD backlight. Do not use the status LED package when a GDI display needs backlight control.
- The 3V3_C rail is controlled by GPIO0 on this board and defaults off. Enable it in the device project when powering external hardware from that switched rail.
- ESP-IDF is intentionally not pinned. ESPHome selects the supported framework version for the installed ESPHome release.

## GPIO mappings

These are the package’s assignments. Check other included packages for conflicts; use the hardware references below for the physical board pinout.

| Function | GPIO | Notes |
| --- | --- | --- |
| I2C SDA | `GPIO9` | Configured by this package. |
| I2C SCL | `GPIO10` | Configured by this package. |
| UART TX | `GPIO11` | Configured by this package. |
| UART RX | `GPIO12` | Configured by this package. |
| Status LED | `GPIO15` | Also GDI LCD backlight; do not use both controls on this pin. |
| SPI clock | `GPIO23` | Configured by this package. |
| SPI MOSI | `GPIO24` | Configured by this package. |
| SPI MISO | `GPIO25` | Configured by this package. |

## Firmware and runtime settings

These settings come from the current YAML. **Configured** describes what the package selects; it does not establish physical validation.

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| `esp32` | Chip variant | `esp32c5` | **configured** | Selects the target chip | Match the fitted hardware. |
| `esp32` | Flash size | `4MB` | **configured** | Sets the firmware flash layout | Match the fitted hardware. |
| `esp32` | CPU frequency | `240MHz` | **configured** | Selects CPU speed | Match the fitted hardware. |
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
| `status_led` | Polarity | `inverted: false` | **configured** | Sets onboard LED polarity | Pin assignment is listed above. |
| Internal Temperature | Sensor platform | `internal_temperature` | **diagnostic** | Reports chip temperature | Chip temperature is not ambient temperature. |
| Internal Temperature | update_interval | `${device_sampling_time}` | **configured** | Sets sampling interval |  |
| Internal Temperature | disabled_by_default | `true` | **configured** | Sets initial entity availability |  |
| Internal Temperature (F) | Sensor platform | `template` | **diagnostic** | Publishes Fahrenheit | Conversion: °C × 9/5 + 32. |
| Internal Temperature (F) | update_interval | `${device_sampling_time}` | **configured** | Sets sampling interval |  |
| Internal Temperature (F) | disabled_by_default | `true` | **configured** | Sets initial entity availability |  |

## Validation

### Wi-Fi base configuration — PASS on ESPHome 2026.12.0b2

The FireBeetle 2 ESP32-C5 Wi-Fi base configuration passed physical boot, Wi-Fi and web-interface checks on 2026-12-09, tested by Pascal. The serial log identifies ESP32-C5 rev1.0, successful setup and a Wi-Fi connection on channel 6 at −51 dBm. The initial association warning clears after connection. The matching web screenshot shows live Wi-Fi diagnostics and 30.2°C / 86.4°F, consistent to displayed precision. The isolated C5 firmware build also passed on this ESPHome version.

This pass covers the tested Wi-Fi/web base. Unused LEDs, I2C, UART and SPI were disabled. Bluetooth, 5 GHz networking, external peripherals and an API-client handshake were not demonstrated by this evidence. The flash-chip message is an optimization advisory rather than a boot failure.

### Earlier validation history

These claims were retained from the earlier YAML header when it was shortened on 2026-10-13. They preserve the original versions and scope; they are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.3
- Recommended ESPHome: 2026.8.x beta or newer
- Config validated: ESPHome 2026.7.3 and 2026.8.0
- Compile validated: ESPHome 2026.7.3 and 2026.8.0
- Hardware validated: Bare-board bring-up, 2026-08-24
- Validation status: Passed compile, serial upload, log check, and web check on a physical FireBeetle 2 ESP32-C5 with no external peripherals attached. I2C, SPI, and UART are configured and visible in boot logs, but external bus devices are not hardware-validated yet.

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Check the exact board revision and the configured GPIO map before wiring. Recipe pin overrides do not validate the package defaults.

## Where to find and references

Component documentation and hardware references are maintained here. Check the exact model or revision; availability and supplier stock have not been checked.

- [wiki.dfrobot.com — reference](https://wiki.dfrobot.com/dfr1222/)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — status_led.html](https://esphome.io/components/status_led.html)
- [esphome.io — i2c.html](https://esphome.io/components/i2c.html)
- [esphome.io — uart.html](https://esphome.io/components/uart.html)
- [esphome.io — spi.html](https://esphome.io/components/spi.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — internal_temperature.html](https://esphome.io/components/sensor/internal_temperature.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

- [CHIP/Matter — ESP32 configuration definitions](https://github.com/project-chip/connectedhomeip/blob/master/config/esp32/components/chip/Kconfig)

[Module catalogue](module-catalogue)
