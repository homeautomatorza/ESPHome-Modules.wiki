# Sensirion SPS30 Particulate Matter Sensor

Provides SPS30 particulate readings and the configured maintenance control.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/sps30.yaml)

## What it provides

- sensor entities
- button entities

Named entities or controls in this file:

- SPS30 PM <1µm Weight concentration
- SPS30 PM <2.5µm Weight concentration
- SPS30 PM <4µm Weight concentration
- SPS30 PM <10µm Weight concentration
- SPS30 PM <0.5µm Number concentration
- SPS30 PM <1µm Number concentration
- SPS30 PM <2.5µm Number concentration
- SPS30 PM <4µm Number concentration
- SPS30 PM <10µm Number concentration
- SPS30 Typical Particle size
- Air Quality Index (US)
- Air Quality Index (EU)
- SPS30 Fan Clean

Configured sections: `sensor`, `button`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Sensirion SPS30 module, I2C interface used by this package. |
| Supply voltage | 4.5–5.5 V |
| Recommended supply | 5 V |
| Logic voltage | 3.3 V-compatible interface; output-high specification is 2.9–3.37 V. |
| Level converter required? | No — with I2C pull-ups to 3.3 V. |
| Conditions and cautions | The sensor requires a 5 V supply even though the ESP32 bus is 3.3 V. Pull SDA/SCL up to 3.3 V, not the supply rail; select I2C using the module SEL connection. |
| Evidence | [Sensirion SPS30 datasheet, electrical and hardware interface specifications](https://sensirion.com/file/datasheet_sps30) |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |
| `i2c_address` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  sps30: !include
    file: sensors/i2c/sps30.yaml
    vars:
      i2c_address: 0x69
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_sps30` | `platform` | `sps30` |
| `${device_internal_name}_sps30` | `address` | `${i2c_address}` |
| `${device_internal_name}_sps30` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_sps30_aqi_us` | `platform` | `aqi` |
| `${device_internal_name}_sps30_aqi_eu` | `platform` | `aqi` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: ESPHome 2026.7.4 on Room Sense Air validation hardware, 2026-08-17
- Validation status: Hardware validated

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — sps30.html](https://esphome.io/components/sensor/sps30.html)
- [esphome.io — aqi.html](https://esphome.io/components/sensor/aqi.html)
- [esphome.io — index.html](https://esphome.io/components/button/index.html)

[Module catalogue](module-catalogue)
