# Power and logic levels standard

Every sensor and peripheral explainer includes a **Power and logic levels** section before Configuration. Assess direct connections against **3.3 V ESP32 GPIO** unless the page names another controller.

| Field | Required content |
| --- | --- |
| Hardware assessed | Exact chip, breakout/module model and revision where known. Keep bare-chip limits separate from breakout input limits. |
| Supply voltage | Supported operating input range. Absolute maximum ratings are not an operating range. |
| Recommended supply | Supply for the described ESP32 wiring, or Unknown until established. |
| Logic voltage | Signal voltage at the connector; include pull-up voltage for open-drain buses and output range for analogue signals. |
| Level converter required? | Yes, No, Depends, Not applicable or Unknown; state the conditions for that flag. |
| Conditions and cautions | Onboard regulation/shifting, pull-ups, interface direction, grounding and any required signal conditioning. |
| Evidence | Vendor guide, datasheet or schematic for the assessed hardware; identify unverified details. |

- **Yes:** the described wiring requires external translation or attenuation before reaching the controller.
- **No:** the assessed hardware and stated wiring are compatible without an external converter.
- **Depends:** known alternative supplies, interfaces or variants produce different answers; explain each relevant condition.
- **Not applicable:** there is no wired logic interface to the controller, such as a BLE-only sensor.
- **Unknown:** hardware identity or electrical evidence is insufficient. This does not mean that direct wiring is safe.

A regulator does not establish logic-level compatibility. Check onboard level shifters and pull-ups separately. For I2C and 1-Wire, document the bus pull-up rail. For analogue outputs, specify the signal range and the controller's permitted ADC input range; a digital level shifter is not a substitute for suitable analogue conditioning.

A documented voltage range does not prove the assembled device has been tested. Preserve the existing config, compile, hardware and documentation validation distinctions.

## Reusable section

```markdown
## Power and logic levels

Assessed against 3.3 V ESP32 GPIO.

| Field | Value |
| --- | --- |
| Hardware assessed | Unknown — identify the exact module and revision. |
| Supply voltage | Unknown |
| Recommended supply | Unknown |
| Logic voltage | Unknown |
| Level converter required? | Unknown |
| Conditions and cautions | Confirm the module schematic, signal range and any pull-ups before wiring. |
| Evidence | Not established |
```
