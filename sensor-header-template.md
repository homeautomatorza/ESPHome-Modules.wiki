# Sensor Header Template

Sensor forewords use the same usage, exposed entities, authorship and evidence
conventions as the [Board Header Template](board-header-template). This template
makes those conventions available alongside the board template.

```yaml
################################################################################
# <Sensor model> <Measurements or purpose>
################################################################################
# Usage:
#   Add this include to the packages section in the device file.
#   Adjust the path relative to that device file.
# ------------------------------------------------------------------------------
# packages:
#   sensor_package: !include
#     file: sensors/<interface>/<sensor_model>.yaml
#     vars:
#       <required_parameter>: <example_value>
# ------------------------------------------------------------------------------
# This package exposes:
#   - Actual measurements and entities
#   - Required substitutions, bus IDs and calibration settings
# ------------------------------------------------------------------------------
# Author: Pascal Parent
# Organisation: Home Automator (ZA)
# Web: https://www.youtube.com/@homeautomatorza
# Source: <Actual source path; public GitHub URL only after promotion>
# Version: <Approved version and lifecycle suffix>
# Licence: CC0 1.0 https://creativecommons.org/publicdomain/zero/1.0/
# Reference: <Official ESPHome platform/component documentation>
# Reference: <Sensor datasheet or vendor reference>
# ------------------------------------------------------------------------------
# Notes:
#     - <Pin conflicts, power requirements and required substitutions>
# ------------------------------------------------------------------------------
# Compatibility:
#     - Minimum ESPHome: Not established
#     - Recommended ESPHome: Not established
#     - Config validated: Not validated
#     - Compile validated: Not validated
#     - Hardware validated: Not validated
#     - Validation status: Unvalidated; hardware testing required
#     - Evidence: None recorded
# ------------------------------------------------------------------------------
# Spec:
#     - <Interface, operating voltage, measurement range and limitations>
# ------------------------------------------------------------------------------
# WARNING:
# This code carries an "It works on my setup" disclaimer.
# Meaning that it works on my setup but it may not work on yours.
# Use at your own risk.
################################################################################
```

- Replace placeholders and omit the `vars` block when the package needs none.
- Use actual parameter names and meaningful example values. Explain required
  bus IDs, addresses, sampling substitutions and calibration in Notes.
- Set Source to the sensor YAML's public URL only when that file is public.
- Record hardware testing with the sensor physically attached and reporting
  plausible values. A board boot or entity appearing in Home Assistant does
  not establish measurement accuracy.
- State any remaining calibration or physical validation requirements. Keep
  config, compile, hardware and documentation approval separate.
- Do not copy board evidence into a sensor header without sensor-specific proof.

See [Validation](validation) for the meaning of each evidence level.

## Sensor and peripheral wiki pages

Include the [Power and logic levels section](power-and-logic-levels) before Configuration. Use its reusable table and flag definitions. Identify the actual breakout/module, distinguish its supply from logic voltage, and cite hardware evidence. Use Unknown for unresolved values; assess compatibility against 3.3 V ESP32 GPIO unless another controller is named. This requirement applies to peripherals as well as sensors.
