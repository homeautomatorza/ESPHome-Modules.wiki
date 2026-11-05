# SparkFun Rain Gauge

Converts rain-gauge bucket tips into rainfall readings using the configured calibration.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/analogue/sparkfun_rain_gauge.yaml)

## What it provides


Named entities or controls in this file:

- Rainfall Rate
- Total Rainfall
- Rainfall Rate Hourly

Configured sections: `substitutions`, `sensor`.

## Power and logic levels

Assessed against **3.3 V ESP32 GPIO**. See the [power and logic levels standard](power-and-logic-levels) for flag definitions.

| Field | Value |
| --- | --- |
| Hardware assessed | Exact breakout/module and revision not identified by this package. |
| Supply voltage | Unknown — verify the module input, not only the chip supply. |
| Recommended supply | Unknown — establish the module requirements first. |
| Logic voltage | Unknown — establish the analogue output range. |
| Level converter required? | Unknown |
| Conditions and cautions | Check the maximum signal at the ESP32 ADC input and the selected chip's input limits. Use suitable analogue attenuation/conditioning if required, rather than a digital logic converter. |
| Evidence | Hardware-specific electrical evidence not established. |

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `pin` | Not defined here |
| `rain_gauge_internal_filter` | `100ms` |
| `rain_gauge_tip_mm` | `"0.2794"` |
| `rain_gauge_update_interval` | `10s` |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
 sf_rain_gauge: !include
   file: sensors/analogue/sparkfun_rain_gauge.yaml
.   vars:
     pin: GPIO25
     rain_gauge_tip_mm: "0.2794"
     rain_gauge_update_interval: 10s
     rain_gauge_internal_filter: 100ms
```

## Behaviour and setup notes

- Default calibration is 0.2794 mm per bucket tip, matching SparkFun's weather meter documentation.
- The rain switch is a reed/contact sensor. The default 100 ms internal filter is there to reduce switch bounce.
- If the measured rainfall does not match a manual rain gauge, calibrate rain_gauge_tip_mm for the actual collector.

## Selected runtime settings

These values come from the implementation, not just the header. Bus IDs and referenced entities must exist in the assembled device.

| Component or ID | Setting | Value |
| --- | --- | --- |
| `${device_internal_name}_rainfall_rate_mm_min` | `platform` | `pulse_counter` |
| `${device_internal_name}_rainfall_rate_mm_min` | `pin` | `${pin}` |
| `${device_internal_name}_rainfall_rate_mm_min` | `update_interval` | `${rain_gauge_update_interval}` |
| `${device_internal_name}_rainfall_rate_mm_min` | `unit_of_measurement` | `mm/min` |
| `${device_internal_name}_rainfall_rate_mm_h` | `platform` | `template` |
| `${device_internal_name}_rainfall_rate_mm_h` | `update_interval` | `${rain_gauge_update_interval}` |
| `${device_internal_name}_rainfall_rate_mm_h` | `unit_of_measurement` | `mm/h` |

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.0
- Recommended ESPHome: 2026.8 beta or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Not yet
- Validation status: Needs validation

Read [Validation](validation) before treating an entry as tested hardware.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — pulse_counter.html](https://esphome.io/components/sensor/pulse_counter.html)
- [learn.sparkfun.com — hardware-overview](https://learn.sparkfun.com/tutorials/weather-meter-hookup-guide/hardware-overview)

[Module catalogue](module-catalogue)
