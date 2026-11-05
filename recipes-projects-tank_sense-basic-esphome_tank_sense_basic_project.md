# Tank Sense Basic device configuration

Uses an A02YYUW distance sensor to estimate tank water depth, fill percentage
and volume. Dallas temperature and an independent XKC-Y25 low-level input
provide additional measurements.

**Availability:** Prototype code added to the framework development release on
9 October 2026. The public guide remains under review.
**Documentation status:** Draft for review.

## Configuration and behaviour

- Persistent empty/full distance and litres-per-centimetre calibration.
- Water depth, fill percentage and estimated litres/kilolitres calculated every
  five seconds.
- Median smoothing, reading-validity diagnostics and a stale-reading timeout.
- Low/high thresholds with hysteresis.
- The last accepted Dallas temperature is held through invalid readings.
- The independent XKC-Y25 input reports liquid presence near the tank bottom.
- The status LED is deliberately disabled for this prototype.

Use the device YAML from its recipe folder and preserve its package paths and
secret bindings when creating a deployment copy. Complete the tank calibration
before relying on calculated volume.

## Included hardware packages

- [ESP32-C3 Super Mini](boards-esp32-c3_super_mini)
- [A02YYUW](sensors-uart-a02yyuw)
- [DS18B20](sensors-one_wire-ds18b20)
- [XKC-Y25](sensors-binary-xkc_y25_t12v)

## Validation and warnings

The promotion candidate passed ESPHome 2026.9.1 configuration validation.
Supplied startup evidence shows ESPHome 2026.10.0b2 running on an ESP32-C3;
compiler output and an exact source-to-build match were not independently
established. Live distance and Dallas temperature readings were reported.

Full tank-range accuracy, end-to-end calibrated volume and both wet/dry
transitions remain outside the recorded physical-test scope. Verify the actual
tank installation and alert path before use; the prototype is not a
safety-certified alarm or verified pump-protection system.
