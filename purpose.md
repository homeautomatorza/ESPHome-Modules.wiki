# Purpose

HAZA exists to make growing ESPHome setups easier to maintain without hiding how
the device works.

## What It Solves

- Repeated board and network YAML drifts between devices.
- Pin, flash, and bus details become mixed with project behaviour.
- A working personal file is difficult for another maker to understand.
- Automated checks are easily mistaken for proof that hardware works.
- Starting every device from an empty file creates avoidable setup work.

## The Approach

The framework separates reusable concerns into packages under `boards/`,
`common/`, `peripherals/`, and `sensors/`. Boilerplates assemble a clean base
device. Samples explain one idea. Cookbook projects show complete builds and
keep their validation evidence beside the project.

This structure is guidance, not a generator or a promise that every combination
will work. Makers still need to choose the correct board, pins, voltage levels,
power supply, sensors, and safety measures for their own build.

## What Success Looks Like

A useful HAZA project should be easier to read, update, test, and troubleshoot
than a copied flat configuration. Its documentation should also make unfinished
work and validation gaps visible.
