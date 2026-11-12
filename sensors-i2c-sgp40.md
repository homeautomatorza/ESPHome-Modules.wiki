# SGP40 VOC Index and Description

The package reports Sensirion's VOC Index and a text description of how it
compares with the sensor's recent average. It uses an existing I²C bus and
temperature/humidity sensors for compensation.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/sensors/i2c/sgp40.yaml)

## What the description means

Sensirion maps the recent average to 100 with the default algorithm settings.
The description follows that interpretation directly:

| VOC Index | VOC Index Description |
| --- | --- |
| No valid reading yet | Waiting for VOC reading |
| 1–99 | Below usual VOC level |
| 100 | At usual VOC level |
| 101–500 | Above usual VOC level |

These are comparisons with recent conditions, not absolute concentration or
health/safety categories. A reading of 67, for example, displays “Below usual
VOC level.” It does not establish that the room is safe or free of VOCs.
If you override the algorithm's `index_offset`, revise this mapping to match.

The description refreshes when the VOC sensor publishes. It also checks at
`device_sampling_time` so it can show a waiting message during startup. Numeric
VOC sampling, reporting and compensation are unchanged.

## Power and logic levels

| Field | Value |
| --- | --- |
| Hardware assessed | SGP40 breakout used with ESP32-C6 and SHT40 in the documented recipe; exact breakout revision is not recorded. |
| Supply voltage | The recipe connects module VIN/VCC to the C6 3.3 V rail. Check the actual breakout input specification. |
| Recommended supply | 3.3 V for the documented build. |
| Logic voltage | 3.3 V ESP32 I²C bus; verify the breakout's pull-up rail. |
| Level converter required? | Depends — unnecessary when the module's I²C lines and pull-ups are compatible with the documented 3.3 V bus; reassess other modules. |
| Conditions and cautions | Share ground and follow actual VIN/VCC, GND, SDA and SCL labels. No 5 V logic compatibility is claimed. |
| Evidence | SGP40 detection, compensated VOC reporting and web/HA observations on 2026-11-11; no electrical laboratory measurements recorded. |

## Include in a device

This fragment assumes a root-level device YAML with an I²C bus and the shared
SHT40 package already included. Adjust the paths and compensation IDs for the
actual device.

```yaml
packages:
  sgp40: !include
    file: sensors/i2c/sgp40.yaml
    vars:
      humidity: ${device_internal_name}_sht40_humidity
      temperature: ${device_internal_name}_sht40_temperature_c
```

The device supplies `device_internal_name` and `device_sampling_time`.
The SGP40 uses address `0x59`. The platform reads it internally at 1 Hz; the
package's update interval controls reporting. No pins or secrets are assigned
by this module. Compensation must use Celsius temperature and percent humidity.

## Validation

- Numeric VOC Index, SHT40 compensation and shared-bus operation were observed
  on ESP32-C6 with ESPHome `2026.11.0b3`, including the Home Assistant device page,
  on 2026-11-11.
- The new description passes configuration validation on ESPHome `2026.10.0`.
- The actual C++ description lambda was checked with missing/invalid readings,
  the observed value 67 and the boundaries 1, 99, 100, 101 and 500.
- The numerical VOC configuration is unchanged apart from the new text-update
  callback. On 2026-11-11, supplied web and HA views confirmed the startup
  waiting message and the transition to “Below usual VOC level” at VOC Index 89.
  At/above-baseline labels have C++ boundary-check evidence, rather than physical
  event evidence in those captures.
- Module version **2026.0.1**, approved by Pascal on **2026-11-12**.
  Startup and below-baseline behavior were observed on hardware and in Home Assistant.

## References

- [Sensirion: What is the VOC Index?](https://sensirion.com/media/documents/02232963/6294E043/Info_Note_VOC_Index.pdf)
- [ESPHome SGP4x component](https://esphome.io/components/sensor/sgp4x/)
- [Room Sense Plus C6 Alt](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/recipes/projects/room_sense/plus_c6/README.md)
- [Module catalogue](module-catalogue)
