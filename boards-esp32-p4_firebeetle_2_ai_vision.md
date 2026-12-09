# DFRobot FireBeetle 2 ESP32-P4 AI Vision Board

<img src="../../../.github/images/boards/firebeetle_2_esp32_p4_ai_vision_cutout.png" alt="DFRobot FireBeetle 2 ESP32-P4 AI Vision board with two USB connectors and CSI/DSI ribbon connectors" width="200" align="left">

Configures the FireBeetle 2 ESP32-P4 platform with its hosted ESP32-C6 networking and onboard microphone features.

**Documentation status:** Approved for development-channel publication on 2026-12-09; validation scope is recorded below.

<br clear="all">

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/boards/esp32/p4_firebeetle_2_ai_vision.yaml)

## What it provides

- ESP32-P4 board/platform configuration
- status LED configuration
- I2C bus configuration
- UART bus configuration
- SPI bus configuration
- 32 MB PSRAM
- hosted ESP32-C6 SDIO wireless link
- onboard PDM microphone with software enable switch

Named entities or controls in this file:

- Onboard Microphone
- Onboard Microphone RMS Level
- Onboard Microphone Peak Level

Configured sections: `esp32`, `esphome`, `psram`, `esp32_hosted`, `status_led`, `i2c`, `uart`, `spi`, `i2s_audio`, `microphone`, `globals`, `switch`, `sensor`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  board: !include boards/esp32/p4_firebeetle_2_ai_vision.yaml
```

## Hardware specifications

These specification notes were retained from the earlier package header. They require review against the exact fitted board; chip capabilities do not establish firmware support or physical validation.

- ESP32-P4R32 RISC-V processor
- 16 MB flash
- 1 x onboard LED
- onboard ESP32-C6 co-processor for hosted Wi-Fi
- 32 MB PSRAM
- onboard PDM microphone

### Board reference notes

Earlier header notes, separate from the configured GPIO mappings below:

- BOOT: GPIO35
- ESP32-C6 WAKEUP: GPIO6

## Setup notes

These setup notes require review against the exact board revision. The runtime settings below show what the YAML actually configures.

- This is the practical public board package for the FireBeetle 2 ESP32-P4 AI Vision Board.
- ESP32-P4 does not include native Wi-Fi or Bluetooth. Wi-Fi support depends on the onboard ESP32-C6 co-processor and ESP-Hosted firmware.
- Bluetooth is intentionally not enabled in this package. ESP-Hosted BLE rendered web entities during bring-up, but caused a repeatable runtime crash loop on the tested board.
- Pascal's first hardware sample reports ESP-ROM esp32p4-eco2. This file enables ESPHome's ESP32-P4 engineering-sample handling for that hardware.
- The onboard PDM microphone is enabled by default and exposes relative RMS/peak sound-level indicators plus a software enable switch. If a project does not need the microphone, remove or comment out the I2S Audio Bus, Onboard PDM Microphone, Audio State, Audio Control, and Sound Level Sensors sections together.
- MIPI CSI and MIPI DSI hardware are present on the board but not exposed by this package yet.
- DFRobot exposes TX/RX on GPIO37/GPIO38. ESPHome warns that these are strapping pins, so avoid external pull-up/down circuits on that UART.
- SPI pins use the header pinout labels: MI=GPIO30, MO=GPIO29, SCK=GPIO28. Confirm these on hardware before marking the SPI bus hardware validated.
- ESP-IDF is intentionally not pinned. ESPHome selects the supported framework version for the installed ESPHome release.

## GPIO mappings

These are the package’s assignments. Check other included packages for conflicts; use the hardware references below for the physical board pinout.

| Function | GPIO | Notes |
| --- | --- | --- |
| Status LED | `GPIO3` | Active high. |
| I2C SDA | `GPIO7` | Configured by this package. |
| I2C SCL | `GPIO8` | Configured by this package. |
| Microphone data | `GPIO9` | Onboard connection; avoid reassigning while this component is enabled. |
| Microphone clock | `GPIO12` | Onboard connection; avoid reassigning while this component is enabled. |
| SDIO data 0 | `GPIO14` | Onboard connection; avoid reassigning while this component is enabled. |
| SDIO data 1 | `GPIO15` | Onboard connection; avoid reassigning while this component is enabled. |
| SDIO data 2 | `GPIO16` | Onboard connection; avoid reassigning while this component is enabled. |
| SDIO data 3 | `GPIO17` | Onboard connection; avoid reassigning while this component is enabled. |
| SDIO clock | `GPIO18` | Onboard connection; avoid reassigning while this component is enabled. |
| SDIO command | `GPIO19` | Onboard connection; avoid reassigning while this component is enabled. |
| SPI clock | `GPIO28` | Configured by this package. |
| SPI MOSI | `GPIO29` | Configured by this package. |
| SPI MISO | `GPIO30` | Configured by this package. |
| UART TX | `GPIO37` | Strapping pin; avoid external pull-up/down loads. |
| UART RX | `GPIO38` | Strapping pin; avoid external pull-up/down loads. |
| Hosted C6 reset | `GPIO54` | Onboard connection; avoid reassigning while this component is enabled. |

## Firmware and runtime settings

These settings come from the current YAML. **Configured** describes what the package selects; it does not establish physical validation.

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| `esp32` | Chip variant | `esp32p4` | **configured** | Selects the target chip | Match the fitted hardware. |
| `esp32` | Flash size | `16MB` | **configured** | Sets the firmware flash layout | Match the fitted hardware. |
| `esp32` | CPU frequency | `360MHz` | **configured** | Selects CPU speed | Match the fitted hardware. |
| `esp32` | Engineering sample | `true` | **configured** | Enables engineering-sample handling | Match the fitted hardware. |
| `esp32.framework` | Framework | `esp-idf` | **configured** | Selects the firmware framework | No framework version is pinned. |
| `sdkconfig_options` | CONFIG_ESPTOOLPY_FLASHSIZE_16MB | `CONFIG_ESPTOOLPY_FLASHSIZE_16MB: y` | **configured** | Sets the ESP-IDF flash-size option | Build setting; not hardware validation. |
| `i2c` | scan | `true` | **configured** | Scans for I2C devices | Pin assignments are listed above. |
| `uart` | baud_rate | `115200` | **configured** | Sets serial speed | Pin assignments are listed above. |
| `uart` | parity | `NONE` | **configured** | Sets serial parity | Pin assignments are listed above. |
| `uart` | stop_bits | `1` | **configured** | Sets serial stop bits | Pin assignments are listed above. |
| `spi` | interface | `hardware` | **configured** | Selects the SPI implementation | Pin assignments are listed above. |
| `psram` | mode | `hex` | **configured** | Selects PSRAM mode |  |
| `psram` | speed | `20MHz` | **configured** | Sets PSRAM clock |  |
| `esp32_hosted` | type | `sdio` | **configured** | Selects the hosted transport |  |
| `esp32_hosted` | variant | `ESP32C6` | **configured** | Selects the companion chip |  |
| `esp32_hosted` | active_high | `true` | **configured** | Sets reset polarity |  |
| `esp32_hosted` | bus_width | `4` | **configured** | Sets SDIO width |  |
| `esp32_hosted` | sdio_frequency | `10MHz` | **configured** | Sets SDIO clock |  |
| `microphone` | platform | `i2s_audio` | **configured** | Selects microphone integration |  |
| `microphone` | adc_type | `external` | **configured** | Selects audio input type |  |
| `microphone` | pdm | `true` | **configured** | Enables PDM input |  |
| `microphone` | channel | `right` | **configured** | Selects input channel |  |
| `microphone` | sample_rate | `16000` | **configured** | Sets audio sampling rate |  |
| `microphone` | bits_per_sample | `16bit` | **configured** | Sets sample width |  |
| `status_led` | Polarity | `inverted: false` | **configured** | Sets onboard LED polarity | Pin assignment is listed above. |
| Sound level | passive | `false` | **configured** | Controls microphone measurements | Relative levels; not calibrated sound-pressure readings. |
| Sound level | measurement_duration | `1000ms` | **configured** | Controls microphone measurements | Relative levels; not calibrated sound-pressure readings. |
| Microphone enable state | Initial / restore | `true / true` | **configured** | Enables microphone by default and restores its state | Software switch starts/stops sound-level measurements. |
| Onboard Microphone | Control | `template switch` | **configured** | Enables/disables microphone measurements | Paired audio sections must be kept consistent. |
| `esphome` | Build flags | `-DBOARD_HAS_PSRAM` | **configured** | Enables board build features |  |

## Validation

These claims were retained from the earlier YAML header when it was shortened on 2026-10-13. They preserve the original versions and scope; they are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.3
- Recommended ESPHome: 2026.8.x beta or newer
- Config validated: ESPHome 2026.7.3 local CLI, 2026-08-24
- Compile validated: ESPHome 2026.7.3 local CLI, 2026-08-24
- Hardware validated: ESPHome 2026.8.0 serial upload, serial log, and web checks for P4 core, PSRAM, hosted C6 Wi-Fi/network stack, and onboard PDM microphone, 2026-08-24
- Validation status: Beta hardware-validated for core/network/audio bring-up. Bluetooth is excluded until hosted C6 BLE runtime support is stable on this board.

### ESPHome 2026.12.0b2 — 2026-12-09

Physical boot, hosted C6 Wi-Fi and web/base diagnostics passed. The ESP32-P4 reports revision 1.0 and two cores; 32768 KB PSRAM is detected. The web interface shows Connected Channel and live signal diagnostics, and the successful-boot marker is present after 60 seconds. PSRAM detection is not a memory stress test.

The log reports an ESP-Hosted coprocessor major version mismatch and recommends updating the coprocessor from the host. Wi-Fi connects afterward, but resolution of the mismatch is not demonstrated. Keep this as an open compatibility follow-up. Two earlier quick boot attempts are reported; their cause is not established.

This base test disabled the onboard microphone, expansion buses and LEDs. It does not revalidate audio, camera, display, Bluetooth, external peripherals or a Home Assistant API client connection. The earlier audio validation above remains historical.

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Check the exact board revision and the configured GPIO map before wiring. Recipe pin overrides do not validate the package defaults.

## Where to find and references

Component documentation and hardware references are maintained here. Check the exact model or revision; availability and supplier stock have not been checked.

- [wiki.dfrobot.com — reference](https://wiki.dfrobot.com/dfr1172/)
- [www.dfrobot.com — product-2915.html](https://www.dfrobot.com/product-2915.html)
- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [esphome.io — esp32_hosted.html](https://esphome.io/components/esp32_hosted.html)
- [esphome.io — i2c.html](https://esphome.io/components/i2c.html)
- [esphome.io — i2s_audio.html](https://esphome.io/components/i2s_audio.html)
- [esphome.io — i2s_audio.html](https://esphome.io/components/microphone/i2s_audio.html)
- [esphome.io — psram.html](https://esphome.io/components/psram.html)
- [esphome.io — sound_level.html](https://esphome.io/components/sensor/sound_level.html)
- [esphome.io — uart.html](https://esphome.io/components/uart.html)
- [esphome.io — spi.html](https://esphome.io/components/spi.html)
- [esphome.io — status_led.html](https://esphome.io/components/status_led.html)

[Module catalogue](module-catalogue)
