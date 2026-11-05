# SNTP Time Component

Provides a network time source using the supplied timezone and NTP servers.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/time/sntp.yaml)

## What it provides

- standalone network time source using SNTP/NTP

Configured sections: `time`.

## Configuration

Supply these substitutions in the device or included packages unless this file supplies a default:

| Substitution | Default in this file |
| --- | --- |
| `device_internal_name` | Not defined here |
| `device_timezone` | Not defined here |
| `sntp_server_1` | Not defined here |
| `sntp_server_2` | Not defined here |
| `sntp_server_3` | Not defined here |

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  sntp_time: !include common/time/sntp.yaml
```

## Behaviour and setup notes

- Use this package for standalone devices that need time without a Home Assistant connection, such as weather stations and outdoor data loggers.
- Define device_timezone, sntp_server_1, sntp_server_2, and sntp_server_3 in the device YAML or project recipe that includes this package.
- Prefer a trusted nearby Stratum 2 NTP server when you have one available and permission to use it. Avoid Stratum 1 servers for normal device clients.
- The South African NTP Pool servers are a practical public fallback for HAZA examples:
- 0.za.pool.ntp.org
- 1.za.pool.ntp.org
- 2.za.pool.ntp.org
- If a device uses a fixed IP, make sure DNS is configured or override the SNTP servers with IP addresses.

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.6.0
- Recommended ESPHome: 2026.8.0 or newer
- Config validated: ESPHome 2026.7.3, Weather Sense Basic and Wind project recipes, 2026-08-22
- Compile validated: ESPHome 2026.7.3, Weather Sense Wind project recipe, 2026-08-22
- Hardware validated: Not yet
- Validation status: Beta, pending validation

Read [Validation](validation) before treating an entry as tested hardware.

## Alternatives

Compare [home_assistant](common-time-home_assistant). It uses a different package or hardware configuration; review its requirements rather than treating it as a drop-in replacement.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — index.html](https://esphome.io/components/time/index.html)
- [esphome.io — sntp.html](https://esphome.io/components/time/sntp.html)
- [support.ntp.org — RulesOfEngagement](https://support.ntp.org/Servers/RulesOfEngagement)
- [support.ntp.org — NTPPoolServers](https://support.ntp.org/Servers/NTPPoolServers)

[Module catalogue](module-catalogue)
