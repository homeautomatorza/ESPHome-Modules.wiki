# First Firmware Upload

The first ESPHome installation normally uses a USB data cable. Once the device
has joined Wi-Fi and ESPHome's OTA service is working, later firmware updates can
usually be uploaded wirelessly.

Our standard preparation workflow has two separate jobs:

1. Erase old firmware, partitions, and settings from the ESP32.
2. Compile and install the first ESPHome firmware over USB serial.

> [!IMPORTANT]
> We treat a full flash erase as the standard first step before installing new
> firmware on a board. Flashing tools erase the sectors they need for the new
> firmware, but old partitions, settings, and other stored data may remain
> elsewhere in flash. Starting clean has prevented enough avoidable problems in
> our own builds that we do it by default.

## What A Full Erase Removes

Erasing the entire flash removes the existing firmware, partition table, saved
Wi-Fi details, ESPHome preferences, and any other data stored in flash.

Before erasing a board:

- confirm that you have the correct board connected
- back up the existing flash if you may need its firmware or settings later
- check whether the board is a development board or part of a commercial device
- disconnect attached sensors and peripherals when their wiring could interfere
  with boot or serial pins
- close any serial monitor, Arduino IDE, PlatformIO, or other program using the
  same USB port

> [!WARNING]
> Do not erase a commercial device unless you know how to restore it. A full
> erase may remove factory firmware, calibration data, identifiers, or settings
> that are not available for download.

## What You Need

- the exact ESP32 board model and its pinout
- a known-good USB **data** cable
- a USB port on the computer running the browser or ESPHome command
- a Chromium-based browser for browser flashing, such as Chrome, Edge, Brave,
  or Arc
- a prepared ESPHome YAML configuration for the exact board
- the required local secrets and substitutions

A charging-only cable may power the board without creating a serial connection.
If no serial port appears, try a cable that is known to transfer data.

## Erase With ESPConnect

[ESPConnect](https://thelastoutpostworkshop.github.io/ESPConnect/) is an
open-source, browser-based ESP32 and ESP8266 maintenance tool. It uses Web Serial
and includes device information, flash backup, erase, firmware flashing, and a
serial monitor.

ESPConnect is a third-party tool and is not part of ESPHome or this framework.
Use the stable version linked above and inspect the board information before
running an erase.

### Connect The Board

1. Disconnect external power and any wiring that is not needed for flashing.
2. Connect the board directly to the computer with a USB data cable.
3. Open ESPConnect in a supported Chromium-based browser.
4. Select **Connect** and choose the serial device that belongs to the board.
5. Open **Device Info** and confirm that the detected ESP family matches the
   board in front of you.
6. If the existing firmware or settings may matter, make a flash backup before
   continuing.

Only one program can hold the serial port at a time. If ESPConnect cannot open
the port, close ESPHome serial logs and other development tools before trying
again.

### Enter Download Mode If Needed

Many development boards enter the ROM bootloader automatically. If ESPConnect
cannot connect, the board may need manual download mode:

1. Hold the **BOOT** button.
2. Press and release **RESET** or **EN** while still holding **BOOT**.
3. Start the connection attempt.
4. Release **BOOT** after the tool begins communicating with the board.

Button names and timing vary by board. Follow the board manufacturer's flashing
instructions when this sequence does not work.

### Erase The Flash

1. Open **Flash Tools**.
2. Choose the option to erase the entire flash chip.
3. Read the confirmation carefully and verify the detected board again.
4. Start the erase and wait for the success message.
5. Select **Disconnect** so ESPConnect releases the serial port.
6. Unplug and reconnect the board before moving to ESPHome.

After a successful erase, the board has no working application firmware. A blank
board that no longer joins Wi-Fi or produces the old application logs is expected.

## Command-Line Alternative

Espressif's `esptool` can perform the same operation from a terminal:

```bash
esptool --port PORT erase-flash
```

Replace `PORT` with the board's serial port, for example `COM4` on Windows or
`/dev/ttyUSB0` on Linux. Let `esptool` detect the chip unless the board's
documentation tells you otherwise.

Do not use an erase override against a device with Secure Boot or Flash
Encryption unless you understand its security configuration and recovery path.

## Prepare The ESPHome Configuration

Before compiling or flashing:

1. Match the `esp32` board configuration and framework package to the exact
   board model.
2. Check every substitution and required secret.
3. Confirm that Wi-Fi, API encryption, OTA, and fallback access-point settings
   use your local secret values.
4. Check attached sensors, buses, and GPIO assignments against the board pinout.
5. Run a configuration check.
6. Compile the firmware successfully before attempting the upload.

A successful compile proves that ESPHome produced firmware. It does not prove
that the board, pin mapping, sensors, or network settings work on the hardware.

## Flash From ESPHome Device Builder

1. Connect the ESP32 to the computer with the USB data cable.
2. Open the device in ESPHome Device Builder.
3. Select **Install**.
4. Choose the USB or serial installation option offered for the computer to
   which the board is physically connected.
5. Select the correct serial port when prompted.
6. Allow ESPHome to compile the configuration if it has not already done so.
7. Start the installation and leave the board connected until verification and
   reboot complete.
8. Open the device logs and confirm that it boots, connects to Wi-Fi, and starts
   the expected ESPHome components.

If the browser is handling the serial connection, it must support Web Serial.
If ESPHome Device Builder runs on another machine, make sure you choose the
installation method that uses the USB port attached to the browser computer.

## Flash From The ESPHome Command Line

From the directory containing the device configuration:

```bash
esphome run device.yaml --device PORT
```

Replace `device.yaml` with the real configuration filename and `PORT` with the
board's serial port.

The command validates the configuration, compiles it, uploads it, and then opens
the logs. Use `esphome config device.yaml` and `esphome compile device.yaml`
separately first when you want to resolve configuration or build errors before
touching the board.

## Confirm The First Boot

Do not disconnect the board as soon as the progress bar reaches 100%. Read the
serial logs and confirm:

- the firmware boots without a reset loop
- the expected ESP32 chip and flash size are reported
- Wi-Fi connects to the intended network
- the API starts and Home Assistant can discover or connect to the device
- OTA is available for future updates
- expected buses and sensors initialise without repeated errors

Keep the first test on USB power until the configuration and attached hardware
behave as expected.

## Future Uploads

Once the device is online and OTA works, choose the wireless device address from
ESPHome's installation options or run:

```bash
esphome run device.yaml
```

ESPHome can discover the online device or ask which upload method to use. Keep a
USB data cable nearby: network changes, broken firmware, lost OTA credentials,
or a failed update may require another serial upload.

For encrypted OTA on ESPHome `2026.9.0` or newer, configure `encryption:` under
the `esphome` OTA platform to reuse the API encryption key. Existing devices
that require an OTA password need a migration upload before that password can
be removed. Follow [OTA encryption and migration](common-core-settings#ota-encryption-and-migration);
API encryption alone does not require encrypted OTA.

## Troubleshooting

| Problem | What to check |
|---|---|
| No serial port appears | USB data cable, USB driver, hub, connector, and another USB port |
| Port is busy or permission is denied | Disconnect ESPConnect and close serial monitors or other flashing tools |
| Failed to connect to the chip | BOOT/RESET sequence, correct port, cable, and board-specific download mode |
| Upload starts but stalls | Lower the upload speed, shorten the USB path, avoid an unreliable hub, and reconnect the board |
| Firmware uploads but does not boot | Exact board definition, flash mode, framework choice, power supply, and boot-pin wiring |
| Device boots but does not join Wi-Fi | Secret values, SSID availability, signal strength, and supported Wi-Fi band |
| OTA does not appear | First confirm Wi-Fi and ESPHome logs over USB; OTA cannot work until the device is online |

> [!TIP]
> Keep ESPConnect or another serial tool closed while ESPHome is flashing. The
> browser may remain open, but it must release the serial connection first.

## Further Reading

- [ESPConnect](https://thelastoutpostworkshop.github.io/ESPConnect/)
- [ESPConnect source and usage notes](https://github.com/thelastoutpostworkshop/ESPConnect)
- [ESPHome: Physically Connecting To Your Device](https://esphome.io/guides/physical_device_connection/)
- [ESPHome: Getting Started](https://esphome.io/install/getting-started/)
- [Espressif esptool: Basic Commands](https://docs.espressif.com/projects/esptool/en/latest/esp32/esptool/basic-commands.html)
