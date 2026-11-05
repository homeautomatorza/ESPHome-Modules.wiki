# DS18B20 Temperature Sensor

Provides Dallas temperature readings on an existing 1-Wire bus.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/one_wire/ds18b20.yaml)

## What it provides

- 1-Wire bus configuration
- sensor entities

Named entities or controls in this file:

- DS18B20 Temperature
- DS18B20 Temperature (F)

Configured sections: `one_wire`, `sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | DS18B20 IC; verify any probe/breakout wiring separately. |
| Supply voltage | 3.0–5.5 V with external VDD power. |
| Recommended supply | 3.3 V externally powered configuration. |
| Logic voltage | Open-drain DQ; use a 3.3 V pull-up. |
| Level converter required? | No — with 3.3 V VDD and a 3.3 V DQ pull-up. |
| Conditions and cautions | Provide the required external pull-up. Other supplies and parasite-power arrangements require their own wiring assessment; do not assume an unidentified breakout pulls DQ up to 3.3 V. |
| Evidence | [Analog Devices DS18B20 datasheet, electrical characteristics and powering](https://www.analog.com/media/en/technical-documentation/data-sheets/ds18b20.pdf) |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `data_pin` | Not defined here |
| `device_internal_name` | Not defined here |
| `device_sampling_time` | Not defined here |
| `sensor_address` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 ds18b20: !include
   file: sensors/one_wire/ds18b20.yaml
   vars:
     data_pin: GPIO16
     sensor_address: 0x7114d0d446197628
```

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `one_wire` | `pin` | `${data_pin}` |
| `${device_internal_name}_ds18b20_temperature` | `platform` | `dallas_temp` |
| `${device_internal_name}_ds18b20_temperature` | `address` | `${sensor_address}` |
| `${device_internal_name}_ds18b20_temperature` | `one_wire_id` | `${device_internal_name}_1_wire` |
| `${device_internal_name}_ds18b20_temperature` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_ds18b20_temperature_f` | `platform` | `template` |
| `${device_internal_name}_ds18b20_temperature_f` | `update_interval` | `${device_sampling_time}` |
| `${device_internal_name}_ds18b20_temperature_f` | `unit_of_measurement` | `°F` |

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

- [esphome.io — one_wire.html](https://esphome.io/components/one_wire.html)
- [esphome.io — gpio.html](https://esphome.io/components/one_wire/gpio.html)
- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — dallas_temp.html](https://esphome.io/components/sensor/dallas_temp.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

[Module catalogue](module-catalogue)
