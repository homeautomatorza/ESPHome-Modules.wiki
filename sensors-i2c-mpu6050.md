# MPU6050 Accelerometer/Gyroscope Sensor

Provides MPU6050 acceleration, gyroscope and temperature readings.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/mpu6050.yaml)

## What it provides

- sensor entities

Named entities or controls in this file:

- MPU6050 Accelerometer X
- MPU6050 Accelerometer Y
- MPU6050 Accelerometer Z
- MPU6050 Gyroscope X
- MPU6050 Gyroscope Y
- MPU6050 Gyroscope Z
- MPU6050 Temperature
- MPU6050 Temperature (F)

Configured sections: `sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Exact breakout/module and revision not identified by this package. |
| Supply voltage | Unknown — verify the module input, not only the chip supply. |
| Recommended supply | Unknown — establish the module requirements first. |
| Logic voltage | Unknown — module connector levels have not been verified. |
| Level converter required? | Unknown |
| Conditions and cautions | Check onboard regulation and level shifting separately. Verify SDA/SCL pull-ups are compatible with the 3.3 V bus; a regulator alone does not establish logic compatibility. |
| Evidence | Hardware-specific electrical evidence not established. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `i2c_address` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 mpu6050: !include
   file: sensors/i2c/mpu6050.yaml
   vars:
     i2c_address: 0x68
```

## Behaviour and setup notes

- None

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_mpu6050` | `platform` | `mpu6050` |
| `${device_internal_name}_mpu6050` | `address` | `${i2c_address}` |
| `${device_internal_name}_mpu6050` | `update_interval` | `500ms` |
| `${device_internal_name}_mpu6050_temperature_f` | `platform` | `template` |
| `${device_internal_name}_mpu6050_temperature_f` | `update_interval` | `never` |
| `${device_internal_name}_mpu6050_temperature_f` | `unit_of_measurement` | `°F` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.6.0 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3 before earth tremour sample split
- Hardware validated: Not yet
- Validation status: Needs validation

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/sensor/index.html)
- [esphome.io — mpu6050.html](https://esphome.io/components/sensor/mpu6050.html)
- [esphome.io — template.html](https://esphome.io/components/sensor/template.html)

[Module catalogue](module-catalogue)
