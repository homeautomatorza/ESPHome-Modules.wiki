# Using A Level Shifter

ESP32 GPIO uses 3.3 V logic. Some sensors, displays, and other modules use 5 V
logic, while others may use 1.8 V. A level shifter translates the logic signal
between those voltage domains.

> [!WARNING]
> A level shifter is not a power converter. It protects and translates signal
> lines; it does not turn a 3.3 V supply into a 5 V supply or make a GPIO pin
> capable of powering a sensor.

Espressif specifies 3.6 V as the GPIO voltage-tolerance limit for ESP chips. Do
not connect a 5 V signal directly to an ESP32 GPIO pin.

## First Check Whether You Need One

Check the documentation for the exact board and module before adding a level
shifter.

- A module powered from 5 V does not always use 5 V logic.
- Some breakout boards already include level shifting or output protection.
- An open-drain output may be safe when it is pulled up to 3.3 V, but the
  breakout board may have its own pull-up resistor connected to 5 V.
- A 3.3 V output is not guaranteed to register as HIGH on every 5 V input.

Look for the module's supply voltage, GPIO voltage, output type, and input HIGH
threshold. If the documentation is unclear, do not guess from the connector
labels or board colour.

## Choose The Right Type

The signal type matters as much as the voltage.

| Signal | Direction | Suitable approach |
|---|---|---|
| I2C SDA and SCL | Bidirectional, open-drain | Bidirectional open-drain level shifter with suitable pull-ups |
| UART TX and RX | One direction per wire | Directional translator, with one channel for each direction |
| SPI | Mostly one direction per wire | Direction-controlled translator matched to the signal speed |
| Simple digital sensor output | Sensor to ESP32 | One-way 5 V-to-3.3 V translator |
| ESP32 output to a 5 V input | ESP32 to device | One-way 3.3 V-to-5 V translator when the device requires a higher HIGH level |

The small four-channel boards commonly sold for I2C often use MOSFETs and have
`LV`, `HV`, and matching low-side/high-side channels. They are useful for I2C
and other compatible open-drain signals. Do not assume that the same board is a
good choice for fast SPI, addressable LEDs, or every push-pull signal.

> [!IMPORTANT]
> Read the translator or breakout-board documentation. Labels such as `LV/HV`,
> `A/B`, `VCCA/VCCB`, `DIR`, and `OE` describe different designs and are not
> interchangeable instructions.

## Typical 3.3 V To 5 V Wiring

For a breakout labelled `LV` and `HV`:

| Level-shifter connection | Connect to |
|---|---|
| `LV` | ESP32 `3V3` |
| `HV` | The peripheral's 5 V logic supply |
| `GND` | Common ground shared by the ESP32, peripheral, and level shifter |
| `L1`, `L2`, and so on | ESP32-side signals |
| Matching `H1`, `H2`, and so on | Peripheral-side signals |

The channel numbers must match. `L1` translates to `H1`, `L2` translates to
`H2`, and so on.

```text
ESP32 side             Level shifter             5 V device side

3V3  ---------------- LV        HV ---------------- 5V logic supply
GND  ---------------- GND      GND ---------------- GND
GPIO ---------------- L1        H1 ---------------- signal
```

This diagram shows the common pattern, not a universal pinout. Follow the
documentation printed for the actual level shifter in front of you.

## I2C Example

I2C uses open-drain SDA and SCL lines, so both lines need bidirectional
translation when the two sides use different logic voltages.

| ESP32 side | Level shifter | 5 V I2C device side |
|---|---|---|
| `3V3` | `LV` | |
| | `HV` | `5V` logic supply |
| `GND` | `GND` | `GND` |
| `SDA` | `L1` to `H1` | `SDA` |
| `SCL` | `L2` to `H2` | `SCL` |

I2C depends on pull-up resistors. A suitable translator allows each side to be
pulled up to its own logic voltage. Check whether the translator and sensor
breakout already include pull-ups before adding more. Too many pull-ups in
parallel can make the effective resistance too low and cause communication
problems.

## UART, SPI, And GPIO

UART and SPI signals are normally push-pull and have known directions.

- For UART, shift ESP32 TX toward the device and shift the device TX back toward
  ESP32 RX.
- For SPI, check every line separately. Clock and controller output lines travel
  toward the peripheral, while MISO travels back toward the ESP32.
- For a digital sensor output, shift the signal toward the ESP32.
- If the translator has `DIR` or `OE` pins, wire and configure them exactly as
  its datasheet requires.

A resistor divider can reduce a single slow, one-way digital signal when it has
been properly calculated. It cannot shift a signal upward, and it is not a
replacement for a bidirectional I2C translator.

## Power-Up And Testing

1. Disconnect USB and external power.
2. Confirm which side is low voltage and which side is high voltage.
3. Connect the common ground first.
4. Connect `LV` and `HV` to the correct rails.
5. Connect one signal channel at a time.
6. Check for shorts before applying power.
7. Power the circuit and measure the `LV` and `HV` rails before connecting the
   signal to the ESP32 GPIO.
8. Test the device at a conservative bus speed before increasing it.
9. Check ESPHome logs for communication errors, missing devices, or unstable
   readings.

Do not assume it is safe to power only one side of a translator. Some devices
support partial power-down or power-off protection and others do not.

## Common Problems

| Symptom | Check |
|---|---|
| Sensor is not detected | Common ground, swapped SDA/SCL or TX/RX, channel pairing, and bus address |
| Signal stays HIGH or LOW | Pull-ups, output type, `DIR`/`OE`, and whether both voltage rails are present |
| ESP32 will not boot | Wiring on strapping pins, shorts, and signals forcing a boot pin to the wrong state |
| Works slowly but fails at full speed | Translator type, pull-up values, wiring length, bus capacitance, and signal direction |
| Readings reset or become unstable | Power-supply capacity, grounding, decoupling, and loose breadboard connections |

> [!TIP]
> Prove the sensor on a breadboard before soldering it into the final build. Keep
> the level shifter and jumper wires short, and change one thing at a time when
> debugging.

## Further Reading

- [Espressif: GPIO voltage tolerance](https://docs.espressif.com/projects/esp-faq/en/latest/hardware-related/hardware-design.html)
- [Texas Instruments: A Basic Guide to I2C](https://www.ti.com/lit/an/sbaa565/sbaa565.pdf)
- [Texas Instruments: Voltage-Level Translation Guide](https://www.ti.com/lit/ml/scyb018h/scyb018h.pdf)
- [Texas Instruments: Voltage Translation for I2C Interface Modules](https://www.ti.com/document-viewer/lit/html/SCLA050)
