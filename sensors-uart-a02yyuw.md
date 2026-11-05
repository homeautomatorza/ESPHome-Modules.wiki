# A02YYUW UART distance sensor

Provides the downward distance measurement used by Tank Sense Basic.

**Availability:** Added to the framework development release on 9 October 2026.
**Documentation status:** Draft for review.

## Requirements and setup

Use the A02YYUW UART package with the UART configuration expected by the
sensor. The recorded Tank Sense prototype uses 9600 baud with GPIO20 RX and
GPIO21 TX on an ESP32-C3. These are project wiring choices, not universal pins.

The module requires an existing UART bus configured for 9600 baud, 8N1, with RX.
Supply `uart_port` and `reporting_interval` as include variables, and
`device_internal_name` in the device substitutions.

```yaml
packages:
  a02yyuw: !include
    file: sensors/uart/a02yyuw.yaml
    vars:
      uart_port: ${device_internal_name}_uart_bus0
      reporting_interval: ${device_sampling_time}
```

The path assumes a device YAML at the framework root. The package exposes
**A02YYUW Distance**, with ID `${device_internal_name}_a02yyuw_distance`.
Throttling limits published readings; the sensor continues streaming data.

See the [Tank Sense Basic device explainer](recipes-projects-tank_sense-basic-esphome_tank_sense_basic_project).

## Validation

The promotion candidate passed an ESPHome 2026.9.1 configuration check.
The prototype reported live A02YYUW readings on ESPHome 2026.10.0b2.
That establishes live reporting, not accuracy across a full tank range.

## Warnings

Check the exact module wiring, signal levels and UART assignments before
connection. Revalidate mounting and distance accuracy on the actual tank.
This package does not provide a safety-certified pump-protection system.

## Where to find and references

- [ESPHome A02YYUW component documentation](https://esphome.io/components/sensor/a02yyuw/)
