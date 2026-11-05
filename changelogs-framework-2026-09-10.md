# September–October 2026 framework updates

### Added

- Added the Tank Sense Basic beta recipe with A02YYUW distance readings,
  persistent tank calibration, water depth, fill percentage and estimated
  volume. It includes reading-validity checks, a stale-reading timeout and
  low/high thresholds with hysteresis.
- Added the A02YYUW UART sensor package used by Tank Sense Basic.
- Added the AJ-SR04M ultrasonic distance beta package. Config and compile
  checks passed with ESPHome 2026.8.1; physical distance testing remains pending.
- Added `common/addons/` for optional capabilities that projects explicitly
  include. The diagnostic RGB LED addon is still in development and is not
  yet available as a public package.

### Improved and fixed

- Changed ESP32-C3 Super Mini Board Model metadata to publish once after
  component setup at boot, rather than polling on the device sampling interval.
- Corrected the ESP32-S3 Super Mini onboard RGB LED pin from GPIO8 to GPIO48.
  The default UART RX also uses GPIO48; projects using both must select a
  different UART RX pin.
- Standardised board headers and made config, compile and hardware evidence
  explicit, including test scope and limitations.
- Moved boards requiring validation or retesting, dependent boilerplates and
  unfinished recipes out of the distribution folders into private development.
- Improved wiki navigation, the module catalogue, board and sensor header
  templates, and contributor guidance. Added the Addons index and draft
  diagnostic RGB LED documentation.

### ESPHome compatibility and revalidation

- Recorded targeted ESPHome 2026.9.1 configuration checks for the C3 and S3
  Super Mini packages in their tested project configurations. The S3 bring-up
  configuration also has compile evidence. These checks do not establish
  compatibility for every board feature or recipe.
- Recorded Tank Sense Basic prototype operation on ESPHome 2026.10.0b2,
  including live A02YYUW and Dallas readings. Full tank-range accuracy,
  calibrated volume and both wet/dry transitions of the independent low-level
  sensor remain outside the recorded test scope.
- Broader revalidation of boards and recipes used in builds is planned for
  ESPHome 2026.9 and 2026.10 beta. Record exact versions, configurations,
  compilation results and physical tests as each retest is completed.
