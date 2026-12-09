# Validated board bases and diagnostics — ESPHome 2026.12.0b2

2026-12-09

## Added

- Validated board base packages for ESP32-C2 Devkit Mini, C3 Mini OLED, FireBeetle 2 C6, S3 N16R8 and ESP32-E N16R2, ESP32 D1 Mini, AI-Thinker ESP32-CAM, ESP8266 D1 Mini and D1 Mini Pro.
- The SSD1306 72×40 diagnostic pattern passed visible cycling tests on C3 Mini OLED. Optional ESP8266 chip-voltage reporting passed on D1 Mini and Pro; voltage accuracy is unverified.
- ESP32-CAM basic image capture passed: three 800×600 JPEG snapshots and 23 stream frames in 15 seconds over encrypted API. Manual flashlight control passed separately.

## Improved

- BLE diagnostics have their own web section, with radio status, native enable switch and scanner data. Scanning, switch ON/OFF and layout passed on C3 Super Mini; active proxy-client operation is outside that result.
- Board validation notes now record the passed Wi-Fi/web base on 14 board configurations. New board bases omit untested expansion buses and LEDs; peripheral validation follows in the projects that use them. Existing board packages retain their separately documented historical assignments.
- Eleven online deployed devices completed compile, OTA and reconnection checks on 2026.12.0b2. All six plug relay states and restore policies were preserved. This is device-specific evidence, not universal framework validation.

## Limits and follow-ups

- WT32-ETH01 hardware validation remains deferred.
- P4 hosted-coprocessor version mismatch, S3 Super Mini temperature-display synchronisation and ESP32-CAM invalid temperature samples remain open.
- Stored YAML excludes secrets and requires encrypted API access. This beta's redactor needs compatible credential bindings and capture layouts; configuration validation alone does not prove source generation or recovery. A successful secret-bearing development recovery test is separate from the public redacted profile, whose physical recovery/rebuild remains untested.
- Peripheral pins, complete entity compatibility, voltage accuracy, endurance and unreported API client handshakes are not implied by a Wi-Fi/web base pass.
