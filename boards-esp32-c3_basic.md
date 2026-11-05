# Espressif ESP32-C3 Basic

A minimal ESP32-C3 platform package. GPIO ownership stays with the device configuration rather than a full board pin map.

This is mostly use for internal testing of new sensors and peripherals or off the shelf product that do not use the framework's standard configuration such as the SmartPad Smart Plug.

**Documentation status:** Draft for review. Based on the current YAML and historical validation evidence retained below.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/boards/esp32/c3_basic.yaml)

## What it provides

- ESP32-C3 board/platform configuration

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  board: !include boards/esp32/c3_basic.yaml
```

## Hardware specifications

These specification notes were retained from the earlier package header. They require review against the exact fitted board; chip capabilities do not establish firmware support or physical validation.

- ESP32-C3 RISC-V 32-bit single core
- 2.4 GHz Wi-Fi and Bluetooth LE
- 4 MB flash

## Setup notes

These setup notes require review against the exact board revision. The runtime settings below show what the YAML actually configures.

- Minimal board package for ESP32-C3 devices where GPIO ownership belongs to device-specific packages.

## GPIO mappings

These are the package’s assignments. Check other included packages for conflicts; use the hardware references below for the physical board pinout.

This minimal platform package assigns no GPIOs. Device-specific packages own the pin mapping.

## Firmware and runtime settings

These settings come from the current YAML. **Configured** describes what the package selects; it does not establish physical validation.

| Component | Setting | Value | Status | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| `esp32` | Board profile | `esp32-c3-devkitm-1` | **configured** | Selects the build profile | Match the fitted hardware. |
| `esp32` | Chip variant | `esp32c3` | **configured** | Selects the target chip | Match the fitted hardware. |
| `esp32` | Flash size | `4MB` | **configured** | Sets the firmware flash layout | Match the fitted hardware. |
| `esp32.framework` | Framework | `esp-idf` | **configured** | Selects the firmware framework | No framework version is pinned. |
| `sdkconfig_options` | CONFIG_ESPTOOLPY_FLASHSIZE_4MB | `CONFIG_ESPTOOLPY_FLASHSIZE_4MB: y` | **configured** | Sets the ESP-IDF flash-size option | Build setting; not hardware validation. |
| `sdkconfig_options` | CONFIG_ENABLE_WIFI_STATION | `CONFIG_ENABLE_WIFI_STATION: y` | **configured** | Requests CHIP/Matter Wi-Fi station support | CHIP-specific option; effect in this ESPHome build unverified. |
| `sdkconfig_options` | CONFIG_USE_MINIMAL_MDNS | `CONFIG_USE_MINIMAL_MDNS: y` | **configured** | Requests CHIP/Matter minimal mDNS | CHIP-specific option; effect in this ESPHome build unverified. |

## Validation

These claims were retained from the earlier YAML header when it was shortened on 2026-10-13. They preserve the original versions and scope; they are historical evidence, not a new validation run.

- Minimum ESPHome: Not established
- Recommended ESPHome: Not established; select a version after validation
- Config validated: ESPHome 2026.8.1, SmartPad recipe, 2026-08-26
- Compile validated: ESPHome 2026.8.1, SmartPad recipe, 2026-08-26
- Hardware validated: SmartPad EM32 OTA, encrypted API, logs and web, 2026-08-26
- Validation status: Hardware smoke validated for minimal platform package; relay and metering function tests pending
- Evidence: recipes/projects/smartpad/em32_smart_plug/documents/validation.md

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Check the exact board revision and the configured GPIO map before wiring. Recipe pin overrides do not validate the package defaults.

## Where to find and references

Component documentation and hardware references are maintained here. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — esp32.html](https://esphome.io/components/esp32.html)
- [docs.espressif.com — ESP32-C3-DevKitM-1.html](https://docs.espressif.com/projects/arduino-esp32/en/latest/boards/ESP32-C3-DevKitM-1.html)

- [CHIP/Matter — ESP32 configuration definitions](https://github.com/project-chip/connectedhomeip/blob/master/config/esp32/components/chip/Kconfig)

[Module catalogue](module-catalogue)
