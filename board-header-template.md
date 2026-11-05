# Board Header Template

MCU packages use a compact YAML header and a matching wiki explainer, following
the C3 Super Mini pattern. The header identifies the package, shows how to include
it and keeps critical cautions visible. Detailed documentation lives in the wiki.

**Documentation status:** Updated standard; draft wording for review.

```yaml
################################################################################
# <Manufacturer> <Board model> <Hardware revision>
################################################################################
# Author: <Author Name> <Author Surname>
# Organisation: <Author Organisation>
# Web: <Author Web or GitHub Address>
# Source: <Actual source path; public GitHub URL only after promotion>
# Wiki: <Matching hosted wiki URL, or private wiki reference before promotion>
# Wiki source (draft): <Relative path to the matching repo-local wiki page>
# Version: <Approved version and lifecycle suffix>
# Licence: CC0 1.0 https://creativecommons.org/publicdomain/zero/1.0/
# ------------------------------------------------------------------------------
# Usage (adjust the path relative to the device YAML):
# packages:
#   board: !include boards/<family>/<board_model>.yaml
# ------------------------------------------------------------------------------
# <Critical wiring, boot, power or usage cautions for this exact package>
# ------------------------------------------------------------------------------
# WARNING:
# This code carries an "It works on my setup" disclaimer.
# Meaning that it works on my setup but it may not work on yours.
# Use at your own risk.
################################################################################
```

- Replace every placeholder with information for the exact package and board
  revision. Preserve the package version and lifecycle suffix.
- Keep `Source` directly below `Web` and use `Organisation`. Public source and
  wiki links must match their actual destinations. Until publication, retain a
  relative wiki-source pointer so the local draft is easy to find.
- Keep the disclaimer exactly as shown. Add short, specific cautions for pin
  conflicts, boot requirements, power control and enabled onboard features.
- The include path is relative to the device YAML. Do not copy a framework-root
  example unchanged into a device stored elsewhere.
- Keep explanatory comments beside runtime settings. A header or documentation
  migration must preserve runtime behavior unless a change is authorized.

## Matching wiki page

Use the same relative folder and filename stem as the YAML. Include:

- Purpose, actual exposed features/entities, required substitutions and inclusion.
- Hardware specifications and practical setup notes, with exact-model references.
- A **GPIO mappings** table with `Function`, `GPIO` and `Notes`, sorted by GPIO
  number. Show the package’s assignments and any supported free-pin guidance.
  Link to the physical pinout instead of reproducing it. A minimal package with
  no assigned GPIOs says so explicitly.
- A **Firmware and runtime settings** table with `Component`, `Setting`, `Value`,
  `Status`, `Purpose` and `Notes`. Keep GPIO assignments in the GPIO table.
  `Configured` describes a selected setting, not physical validation.
- Compatibility and validation history: minimum/recommended versions, separate
  config, compile and hardware evidence, dates, scope, recipe overrides and gaps.
  Preserve this evidence before shortening an existing header. Unknown values
  remain explicit, and historical tests remain historical.
- Critical warnings and official component/hardware reference links.

Do not transfer another MCU’s specifications, safe-pin claims or validation.
Hardware capabilities do not establish package support. Partial testing does not
validate omitted buses or alternative pin assignments. New and changed pages
remain drafts until reviewed; wiki publication and YAML promotion need their own
authorization.

Unfinished board packages belong in the private workbench, grouped by MCU family.
Board Model, when present, uses `update_interval: never` and one update after
setup at boot; this standard does not require adding new metadata entities.

See the [C3 Super Mini example](boards-esp32-c3_super_mini),
[Sensor Header Template](sensor-header-template) and [Validation](validation).
