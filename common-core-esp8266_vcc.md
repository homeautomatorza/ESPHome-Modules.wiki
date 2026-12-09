# Optional ESP8266 chip voltage diagnostic

Revision `2026.0.1`, approved for development-channel publication on 2026-12-09. Measures chip supply voltage using ADC VCC mode, not USB input, battery voltage or board input voltage.

## Power and logic levels

| Field | Assessment |
| --- | --- |
| Hardware assessed | ESP8266 D1 Mini and D1 Mini Pro internal ADC VCC reporting |
| Supply voltage | Chip supply measurement; nominal ESP8266 operating rail is about 3.3 V, not a calibrated reading |
| Recommended supply | Power the board normally; this component adds no external supply wiring |
| Logic voltage | No external signal connection used |
| Level converter required? | Not applicable for this internal measurement |
| Conditions and cautions | Leave A0 unconnected; do not combine VCC mode with an A0 analogue sensor. Board divider wiring and voltage accuracy are not independently assessed. |
| Evidence | [ESPHome VCC measurement reference](https://esphome.io/components/sensor/adc/#measuring-vcc); physical reporting on both boards, 2026-12-09 |

## Configuration

```yaml
packages:
  chip_voltage: !include common/core/esp8266_vcc.yaml
```

Requires `device_internal_name` and `device_sampling_time`. Emits Chip Voltage with device-prefixed `_chip_voltage` ID, volts, voltage class, diagnostic category and disabled-by-default discovery. Include it only when VCC mode is wanted; omit it for an external A0 sensor.

## Behaviour and validation

Configuration and installed-firmware reporting passed on ESPHome `2026.12.0b2`, 2026-12-09. D1 Mini reported 2.93 V and Pro 2.90 V, with a 30-second sampling interval. These are ADC-reported values, not independently measured supply voltages. Accuracy and calibration remain unverified. No external ADC input test is claimed.
