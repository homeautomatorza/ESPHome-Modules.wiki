# Diagnostic RGB LED addon

This optional addon uses an existing RGB light to show connection and fault
states locally. It can help with troubleshooting and device support without
requiring Home Assistant automations.

## Availability and validation

The addon is in development. Its intended framework path is
`common/addons/info_rgb_led.yaml`; that package is not published yet.

A deployment compiled with ESPHome 2026.9.1 on 3 October 2026 after a light
effect overload correction. Automatic colours, fault priority, connection
changes, enable-switch persistence and dimming still need physical testing.
This page is a documentation draft for review.

## Requirements and inclusion

- Wi-Fi and an existing RGB-capable light defined by the board or device.
- A `device_internal_name` substitution.
- The default light ID is `${device_internal_name}_onboard_rgb_led`.
  Override `status_led_light_id` for another light.
- Include the addon alongside the board, network and core packages.
  It does not configure API or MQTT itself.

An external RGB LED needs its own light definition and wiring. Select the LED
type, GPIOs, supply and any resistors or level conversion for the actual
hardware. This addon supplies no pin mapping or LED driver.

## Status colours

The first matching state takes priority.

| Priority | State | Output |
| --- | --- | --- |
| 1 | ESPHome component error or explicit device fault | Solid red |
| 2 | Wi-Fi disconnected or connecting | Blue, 500 ms on / 500 ms off |
| 3 | Wi-Fi connected and an API state subscriber or MQTT broker connected | Solid green |
| 4 | Wi-Fi connected without either consumer connection | Solid blue |

An API state subscriber is usually Home Assistant; log-only clients do not
count. MQTT connectivity means a broker connection, not confirmation that
Home Assistant received a message. Either transport can produce green.

## Configuration and controls

| Substitution | Default | Meaning |
| --- | --- | --- |
| `status_led_light_id` | `${device_internal_name}_onboard_rgb_led` | Existing RGB light to control |
| `status_led_initial_brightness` | `0.30` | Initial brightness, as a fraction |
| `status_led_dimmed_brightness` | `0.20` | Brightness after dimming |
| `status_led_dim_after_ms` | `120000` | MCU uptime in milliseconds before dimming |

Dimming applies to all status colours and stays active until reboot.
The **Status LED Enabled** switch restores its previous setting. Turning it
off turns the light off and allows manual control; turning it on returns
control to the addon within 500 ms.

Device logic can call `${device_internal_name}_status_led_set_fault` with
`active: true` or `false`. The project must decide when to raise and clear a
fault; the addon does not detect device-specific failures itself.

## Tradeoffs and limitations

- The addon checks state every 500 ms and takes control of the selected light,
  including clearing its effect. Other light automations can conflict with it.
- Disabling indication also disables visible fault indication.
- Green describes connectivity; it does not prove that the project's sensors
  or other functions work correctly.
- A flashing-white locator is planned but is not implemented.

See the [Addons index](addons) for the addon category and availability.
