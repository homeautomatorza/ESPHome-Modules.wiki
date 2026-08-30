# Validation

HAZA records different kinds of evidence separately. This prevents a YAML check
from being mistaken for proof that a sensor, power path, relay, or complete
device works on real hardware.

## Evidence Levels

| Term | What it means | What it does not prove |
|---|---|---|
| Config validated | ESPHome accepted the YAML and resolved its configuration | Firmware was built or hardware works |
| Compile validated | ESPHome produced firmware for the selected target | Firmware was flashed or the circuit works |
| Hardware validated | The documented revision was physically tested and produced the recorded values or behaviour | Every board revision, wiring choice, or environment will behave identically |
| Documentation approved | Pascal reviewed the user-facing instructions and claims | The hardware has been tested unless hardware evidence is also recorded |

`Needs validation` means a useful check is still missing. `Not tested` means no
current evidence is recorded for that level. Historical hardware experience is
not presented as a current retest.

## Where Evidence Lives

- Reusable YAML packages record compatibility and validation in their headers.
- Boilerplates record the ESPHome versions used for config and compile checks.
- Cookbook projects keep a `validation.md` file beside the project when detailed
  evidence is available.
- The [Changelog](changelog) records framework-wide compatibility updates.

## What Hardware Evidence Should Record

A useful hardware note identifies:

- the board and module or sensor tested
- the ESPHome version
- upload or flashing result
- relevant logs or web checks
- live values or observed behaviour
- the date
- limitations, exclusions, and follow-up work

For a relay, motor, heater, pump, mains-powered device, or safety-related build,
a boot log alone is not enough. The output path and the safety controls need
appropriate real-world testing.

## Beta Versions

The framework uses a `b` version suffix for public beta packages that have not
completed the required hardware validation. A package can also remain beta when
only part of a larger hardware feature set has been tested. Read the status text
rather than inferring readiness from the filename.

## Before Reporting A Pass

1. Confirm the exact file revision and hardware model.
2. Record config and compile results independently.
3. Flash by an appropriate method and inspect logs.
4. Exercise the actual sensor, control, bus, or peripheral behaviour.
5. Record failures and exclusions as carefully as successes.
6. Remove secrets and private infrastructure details from public evidence.
