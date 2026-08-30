# Finding Your Way Around ESPHome

ESPHome Device Builder is the interface used to create configurations, compile
firmware, install it on devices, and read their logs. It is the workbench on the
computer or Home Assistant host. The ESPHome firmware is what eventually runs
on the ESP32 itself.

This page is a guided tour of the interface, not a description of every button.
The aim is to help you know where you are, what each main action does, and what
to check before moving to the next step.

> [!NOTE]
> This guide describes the newer ESPHome Device Builder introduced in 2026 and
> bundled by default from ESPHome 2026.6. Labels and button positions may move
> slightly between releases, but the workflow remains the same.

## The Three Things You Are Working With

It helps to keep these separate:

| Part | Where it runs | What it does |
|---|---|---|
| ESPHome Device Builder | Home Assistant, a desktop app, container, or another computer | Manages YAML, builds firmware, installs it, and opens logs |
| ESPHome firmware | The ESP32 or ESP8266 | Reads sensors, controls outputs, joins the network, and talks to Home Assistant |
| Home Assistant | Your Home Assistant host | Uses the entities exposed by the ESPHome device |

Editing YAML changes the configuration file in Device Builder. It does not
change the physical device until you compile and install the resulting firmware.

## The Device List

The main Device Builder page lists the configurations it manages. The default
card view gives each device its own panel with its name, configuration filename,
connection status, and main actions.

The controls above the list can include:

- search
- card, table, and YAML views
- platform, area, label, and status filters
- multiple-device selection for bulk actions
- a section for discovered ESPHome devices that are not yet managed by this
  Device Builder

Use search and filters when the list starts growing. Device names that look
obvious with three devices become much less helpful when there are thirty.

<!-- Screenshot to add: assets/esphome-device-builder-device-list.png -->

## The Main Actions On A Device

The exact icons may change, but every managed device needs the same basic
actions.

| Action | What it does | What it does not prove |
|---|---|---|
| **Edit** | Opens the visual or YAML configuration editor | That the configuration is valid or installed |
| **Validate** | Checks the YAML structure, components, options, and substitutions | That firmware compiles or hardware works |
| **Install** | Compiles the firmware and opens the available upload methods | That the physical sensors behave correctly after boot |
| **Logs** | Shows messages from the running device over USB or the network | That every value in the log is accurate or calibrated |
| **Clean Build Files** | Removes generated build output so the next compile starts clean | It does not erase firmware from the ESP32 |

> [!IMPORTANT]
> **Validate**, **compile**, **upload**, and **hardware validation** are different
> evidence levels. A green validation result is useful, but it is not a physical
> test.

<!-- Screenshot to add: assets/esphome-device-card-actions.png -->

## Status Badges

A device may show information such as:

- Online or Offline
- the ESPHome version running on the device
- whether the saved configuration matches the deployed firmware
- update availability
- labels, area, platform, or connection details

Treat an Offline badge as a starting point, not a diagnosis. The device may be
powered off, outside Wi-Fi range, using a changed address, asleep, blocked by the
network, or running firmware that Device Builder cannot currently identify.

Newer Device Builder releases let you select some status badges to open more
connection detail. When available, use that before changing YAML at random.

## Creating Or Importing A Device

The create-device flow may offer several starting points:

- a guided setup for a new device
- importing an existing `.yaml` or `.yml` configuration
- an empty configuration for writing or pasting your own YAML
- adopting or taking control of a discovered ESPHome device

For this framework, start with the appropriate project, recipe, or boilerplate
instead of building an unrelated configuration in the wizard and trying to
merge it later.

Before accepting the generated configuration, confirm:

- the exact ESP32 model
- the board package
- the device name and friendly name
- Wi-Fi and API requirements
- the correct framework or recipe files

<!-- Screenshot to add: assets/esphome-create-device-dialog.png -->

## The Configuration Editor

Device Builder includes a structured visual editor and a YAML editor. The visual
editor is useful for discovering components and understanding how a device is
assembled. YAML remains the clearest view when working with framework packages,
substitutions, reusable includes, and recipe files.

Depending on the selected board and component, the editor may also show:

- available components
- required and optional fields
- dependency information
- pin capabilities and existing pin use
- validation messages close to the affected setting

The editor can help, but the board pinout and component documentation still win.
Similar-looking ESP32 boards do not share every pin or peripheral.

<!-- Screenshot to add: assets/esphome-configuration-editor.png -->

## YAML, Packages, And Secrets

An ESPHome device may use more than one YAML file. A small device configuration
can pull in board, network, sensor, and common settings through packages or
includes.

When reading a configuration, look for:

```yaml
substitutions:
packages:
wifi:
api:
ota:
```

Values written as `!secret name_here` come from a separate secrets file. Keep
real Wi-Fi passwords, API encryption keys, OTA credentials, and private network
details out of screenshots, bug reports, public repositories, and copied YAML.

> [!WARNING]
> Device Builder and ESPHome usually redact known secret values, but do not rely
> on that alone. Read logs and screenshots before sharing them.

## Validate Before You Compile

Use **Validate** after editing a configuration. Validation checks whether ESPHome
understands the YAML and whether the selected components and options fit their
schemas.

A validation error normally points to a file, line, option, or missing value.
Read from the first meaningful error instead of fixing every later message at
once; one indentation or package error can create many follow-on errors.

Validation can pass while the project still has:

- incorrect physical wiring
- the wrong GPIO for the actual board
- a sensor at a different I2C address
- insufficient power
- incorrect calibration
- unavailable Wi-Fi at the installation location

<!-- Screenshot to add: assets/esphome-validation-result.png -->

## Compile And Install

Selecting **Install** starts or offers to start a firmware build, then presents
the upload methods available in that Device Builder installation.

Current Device Builder versions may offer:

| Method | Use it when |
|---|---|
| Web Serial | The board is attached by USB to the computer running the browser |
| Server-side USB | The board is attached to the machine hosting Device Builder or Home Assistant |
| Wireless or OTA | ESPHome is already running and reachable on the device |
| ESPHome Web download | You want to move the firmware through the browser flashing flow |
| Manual `.bin` download | You need the compiled firmware for another trusted flashing tool |

For a new or repurposed board, follow [First Firmware Upload](first-firmware-upload).
Our standard process erases the old flash first and then performs the initial
ESPHome installation over USB serial.

<!-- Screenshot to add: assets/esphome-install-methods.png -->

## The Job Queue

Compiles, installations, and clean operations run as jobs. Device Builder can
show queued and active work, progress, recent history, and cancellation controls.

When a build appears to be doing nothing:

1. Check the job queue.
2. Open the job details or build output.
3. Look for the first real error.
4. Confirm that another job is not already using the same device or serial port.

Do not start the same upload repeatedly. That usually adds more jobs without
fixing the first failure.

<!-- Screenshot to add: assets/esphome-job-queue.png -->

## Reading Logs

Logs are the best evidence of what the running firmware is doing. Device Builder
can connect over USB serial or through the network, depending on how the device
is available.

During the first boot, look for:

- the detected chip and board information
- reset reasons or repeated boot loops
- Wi-Fi connection and IP assignment
- API and OTA startup
- I2C, UART, SPI, or other bus initialisation
- sensor detection and sensible values
- warnings, retries, and repeated communication failures

Logs can contain device names, network details, identifiers, and diagnostic
values. Sanitize them before sharing.

<!-- Screenshot to add: assets/esphome-device-logs.png -->

## Clean Build Files

Use **Clean Build Files** when generated build output may be stale, especially
after changing boards, frameworks, platform versions, or dependencies. Cleaning
is also a sensible early step when a compile fails in a way that does not match
the current YAML.

Cleaning removes generated files on the Device Builder host. It does not:

- erase the ESP32
- remove the saved YAML configuration
- remove local secrets
- prove that the next build will work

The next compile will take longer because ESPHome must rebuild the removed files.

## A Reliable First Workflow

1. Choose the correct recipe, project, or boilerplate.
2. Confirm the exact board and attached hardware.
3. Add local substitutions and secrets.
4. Open the configuration in Device Builder.
5. Validate the YAML.
6. Compile the firmware.
7. Erase and perform the [first firmware upload](first-firmware-upload) over USB.
8. Read the serial logs.
9. Confirm Wi-Fi, API, OTA, buses, sensors, and outputs.
10. Add or review the device in Home Assistant.
11. Record the real validation evidence.

After this first pass, normal configuration changes can usually use OTA. Keep a
USB data cable nearby for recovery.

## Screenshot Plan

The page is designed to work without screenshots, but these images will make a
future visual and video pass easier:

| Screenshot | What it should show | Suggested filename |
|---|---|---|
| Device list | Search, view controls, filters, and two or three example device cards | `esphome-device-builder-device-list.png` |
| Device actions | Edit, Install, Logs, and overflow menu | `esphome-device-card-actions.png` |
| Create dialog | Import, empty configuration, and guided options | `esphome-create-device-dialog.png` |
| Editor | Structured view and YAML view without secrets | `esphome-configuration-editor.png` |
| Validation | A clean successful validation and a useful error example | `esphome-validation-result.png` |
| Install methods | Web Serial, server USB, OTA, and download choices | `esphome-install-methods.png` |
| Job queue | A compile or installation in progress | `esphome-job-queue.png` |
| Logs | A successful boot with private details removed | `esphome-device-logs.png` |

Store the source screenshots under `wiki/assets/`. Copy that directory with the
rest of the Wiki source during publication, and use the same images as the
visual outline for a later video tutorial.

## Further Reading

- [ESPHome: Getting Started](https://esphome.io/install/getting-started/)
- [ESPHome: Install ESPHome](https://esphome.io/install/)
- [ESPHome 2026.6: Meet The New Device Builder](https://esphome.io/blog/2026/06/17/esphome-2026-6/)
- [First Firmware Upload](first-firmware-upload)
- [Installation](installation)
- [Validation](validation)
