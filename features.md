# Features

The framework focuses on maintainable ESPHome configuration rather than hiding
ESPHome behind another system.

## Reusable Packages

Board, network, time, display, sensor, and peripheral configuration can be
included where it is needed. Fixes to shared behaviour can then be reviewed in
one place instead of copied into several devices.

## Board-Aware Starting Points

Board packages keep platform, memory, pin, bus, and onboard hardware details
close to the board. Boilerplates combine supported board packages with a small
base device configuration.

## Three Recipe Types

- Boilerplates provide a clean device base.
- Samples demonstrate one sensor or coding pattern.
- Projects document complete maker builds and their variants.

## Evidence-Specific Status

Config validation, compile validation, physical hardware testing, and
documentation approval are recorded separately. A successful automated check
is not relabelled as a hardware test.

## Module Metadata

Public YAML headers explain how to include the file, what it exposes, required
versions, references, important limitations, and available validation evidence.
Coverage is still being improved as the 2026 rebuild continues.

## Local Overrides Remain Possible

ESPHome packages do not prevent project-specific configuration. A device can
include a shared package and still add or override behaviour where its hardware
requires it. Review the resulting ESPHome configuration before flashing.
