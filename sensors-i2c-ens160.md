# ENS160 Volatile Organic Compound (VOC) and eCO₂ Sensor

<img src="../../../.github/images/sensors/i2c/adafruit_ens160.png" alt="Adafruit ENS160 MOX gas sensor breakout with STEMMA QT connectors" width="200" align="left">

Provides ENS160 estimated CO2, total volatile organic compounds and air-quality-index readings.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/ens160.yaml)

Photo: Adafruit ENS160 breakout; other ENS160 modules may use a different layout.

<br clear="left">

## What it provides

- sensor entities
- text sensor entities

Named entities or controls in this file:

- ENS160 eCO2
- ENS160 Total Volatile Organic Compounds
- ENS160 Air Quality Index
- ENS160 eCO2 Classification
- ENS160 TVOC Level
- ENS160 Air Quality Rating

Configured sections: `sensor`, `text_sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Adafruit ENS160 STEMMA QT breakout shown above; these values do not describe every ENS160 module. |
| Supply voltage | VIN: 3–5 V |
| Recommended supply | 3.3 V on VIN for the described 3.3 V ESP32 wiring. |
| Logic voltage | 3–5 V interface support through onboard level shifting; use the 3.3 V configuration here. |
| Level converter required? | No — for this Adafruit breakout powered from 3.3 V VIN. |
| Conditions and cautions | SCK is I2C SCL; SDI is I2C SDA. The breakout includes regulation and level shifting. 3Vo is a regulator output, not VIN. Reassess other breakouts or wiring that places 5 V on the ESP32 bus. |
| Evidence | [Adafruit ENS160 guide, Power Pins and I2C Logic Pins](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-ens160-mox-gas-sensor.pdf) |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |
| `humidity` | Not defined here |
| `i2c_address` | Not defined here |
| `temperature` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 ens160: !include
   file: sensors/i2c/ens160.yaml
   vars:
     i2c_address: 0x52
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `ens160_i2c` | `platform` | `ens160_i2c` |
| `ens160_i2c` | `address` | `${i2c_address}` |
| `ens160_i2c` | `update_interval` | `${device_sampling_time}` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.6.0 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Not yet
- Validation status: Needs validation

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [Adafruit ENS160 MOX Gas Sensor guide (PDF)](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-ens160-mox-gas-sensor.pdf)
- [Adafruit ENS160 hardware guide](https://learn.adafruit.com/adafruit-ens160-mox-gas-sensor)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — ens160.html](https://esphome.io/components/sensor/ens160.html)
- [esphome.io — index.html](https://esphome.io/components/text_sensor/index.html)
- [esphome.io — template.html](https://esphome.io/components/text_sensor/template.html)
- [www.sciosense.com — reference](https://www.sciosense.com/ens16x-digital-metal-oxide-multi-gas-sensor-family/)
- [www.umweltbundesamt.de — german-committee-on-indoor-air-guide-values](https://www.umweltbundesamt.de/en/topics/health/commissions-working-groups/german-committee-on-indoor-air-guide-values)

[Module catalogue](module-catalogue)
