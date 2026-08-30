# Bugs And Problem Reports

Use [GitHub Issues](https://github.com/homeautomatorza/ESPHome-Modules/issues) for
broken YAML, stale documentation, compatibility regressions, and reproducible
module or recipe problems.

## Before Opening An Issue

- Check the file's validation header and known limitations.
- Confirm that the package matches the exact board or sensor model.
- Run an ESPHome config check with the version you are using.
- Search existing issues for the same board, component, or error.
- Reduce the problem to the smallest configuration you can reproduce safely.

## Include

- board and hardware model, including revision when known
- affected framework path or recipe
- ESPHome version and installation method
- whether config and compile checks pass
- what you expected
- what happened instead
- the smallest relevant YAML and log section
- wiring, voltage, address, or pin details that affect the problem

## Remove Before Posting

Remove Wi-Fi credentials, API and OTA keys, passwords, private hostnames, IP
addresses, webhook URLs, tokens, email addresses, device identifiers, and
unrelated logs. Replace them with clear placeholders such as `YOUR_WIFI_SSID`.

> [!IMPORTANT]
> If a real credential has already been posted, remove it and rotate it. Editing
> a comment does not guarantee the original value has disappeared from every
> notification or cached copy.

## Safety Problems

Disconnect power before changing wiring. Do not ask others to diagnose exposed
mains wiring from a photo. For mains, battery charging, pumps, gates, heaters,
or other hazardous loads, use correctly rated parts and qualified local help.

## Feature And Cookbook Ideas

Feature requests and cookbook suggestions can also use
[GitHub Issues](https://github.com/homeautomatorza/ESPHome-Modules/issues). Mark
the request clearly and explain the hardware and problem it is intended to
solve. An idea is not a commitment or a validation claim.
