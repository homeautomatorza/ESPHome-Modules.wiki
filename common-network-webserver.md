# Web Server Common Component for ESP32

Configures the local ESPHome web interface, authentication and diagnostic sorting groups.

**Documentation status:** Draft for review. Based on the current YAML and its recorded header evidence.

[Configuration source](https://github.com/homeautomatorza/ESPHome-Modules/blob/dev/common/network/webserver.yaml)

## What it provides

- web server configuration

Named entities or controls in this file:

- Wi-Fi Diagnostic
- BLE Diagnostic
- Hardware Information

Configured sections: `web_server`.

Secret bindings: `web_server_password`, `web_server_user`. Keep values in the device secrets file.

## Include in a device

Paths in this example assume a device YAML at the framework root. Adjust the path and any example GPIOs for your device; the example is not wiring validation.

```yaml
packages:
  webserver: !include common/network/webserver.yaml
```

## Validation

These are the recorded header claims, with their original versions and scope. They are historical evidence, not a new validation run.

- Minimum ESPHome: 2026.7.0
- Recommended ESPHome: 2026.7.3 or newer
- Config validated: ESPHome 2026.7.3
- Compile validated: ESPHome 2026.7.3
- Hardware validated: Room Sense Basic validation device, 2026-08-02
- Validation status: Hardware validated

Read [Validation](validation) before treating an entry as tested hardware.

## Warnings

- Review access and network settings for the intended installation. Do not publish real credentials or private network settings.

## Where to find and references

References supplied with the YAML. Check the exact model or revision; availability and supplier stock have not been checked.

- [esphome.io — web_server.html](https://esphome.io/components/web_server.html)

[Module catalogue](module-catalogue)
