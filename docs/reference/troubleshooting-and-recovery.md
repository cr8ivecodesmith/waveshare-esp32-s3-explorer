# Troubleshooting and firmware recovery

This is a first-stop reference for the **Waveshare ESP32-S3-Touch-LCD-1.54 (touch version)**. It summarizes documented checks, not hardware-validated fixes. Consult the manufacturer's links before changing flash configuration.

## Start with the symptom

| Symptom | First checks |
| --- | --- |
| Nothing powers on | USB-C cable and power source; battery installation and insulating sheet per manufacturer |
| No port on computer | Try a known **data-capable** USB cable; inspect available ports; follow the vendor BOOT procedure |
| Port visible but upload denied | On Linux inspect device permissions and group membership (often `dialout`); on Windows check the COM port and apps holding it |
| Can't see USB from WSL2 | Flash via native Windows Arduino IDE first; WSL2 requires separate USB forwarding |
| Compile errors or missing headers | Confirm `ESP32 by Espressif Systems` version **3.2.0** and the library versions in Waveshare's *exact board* package |
| Upload succeeds but nothing on display | Reset or power cycle, check touch-model example and screen initialization; investigate errors before changing pins |
| Serial monitor empty | For native ESP32-S3 USB, Waveshare notes that `Serial.println()` may need **USB CDC On Boot** enabled |
| Lost factory applications | Follow the touch model's official recovery procedure, below |

**Before asking for help**, capture: OS, exact board model, Arduino/ESP32 package version, example name, library versions, port, full error or observed screen behavior, and which step last worked.

## Download / BOOT mode

Waveshare's [user guide](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Instructions-For-Use) states that if the port is not recognized:

1. Disconnect the board.
2. **Press and hold BOOT.**
3. Connect USB while holding BOOT.
4. Release BOOT.
5. Select the newly available port and retry.

After programming, disconnect/reconnect or power cycle if necessary. Only apply these steps to the exact board; don't extrapolate button sequences from another model.

## Factory firmware restoration

Uploading your own sketch replaces the running firmware, but the factory application can be restored using Waveshare's published firmware.

1. Open the [official firmware / assembly guide](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Instructions-For-Use) and its linked [firmware flashing and erasing instructions](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Firmware-Flashing-and-Erasing).
2. Choose the **merged factory image for the Touch version**, not the LCD-only variant or an unrelated ESP32-S3 board.
3. Follow Waveshare's currently published flashing tool instructions. Its guide specifies **flash address `0x00` for its merged factory image**; do not generalize that address to arbitrary binaries or Arduino sketches.
4. Verify the file, destination board, port and flash settings before initiating an erase or flash.
5. Reboot and observe the device.

An **erase** destroys currently stored flash contents. Don't run it as a first response to a bad upload or a blank screen.

## Avoid generic code and pin-number guessing

Several tutorials use a different ESP32 board as their reference. Even the official board documentation contains illustrative code/analysis fragments whose pin assignments differ across examples. **Use the actual downloaded example for the ESP32-S3-Touch-LCD-1.54 and cross-check the board schematic** when mixing code or changing peripheral configuration. Don't blindly ask an agent for a generic ESP32-S3 touchscreen implementation.

## Help an agent help you

A useful diagnostic request:

> I have a Waveshare ESP32-S3-Touch-LCD-1.54 (touch version). I'm using [OS] with [Arduino/ESP32/library versions]. I attempted [example]. Here is the exact build/upload error or what I observed on the device: [details]. Identify the likely failure layer and propose one non-destructive diagnostic at a time. Use the official Waveshare guide, not a generic ESP32 pinout. Ask before changing system settings, erasing flash, or uploading firmware.

## Primary references

- [Waveshare Arduino setup and versions](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Arduino)
- [Waveshare user guide and factory firmware](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Instructions-For-Use)
- [Waveshare resources and examples](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Resources-And-Documents)
- [Microsoft: USB passthrough to WSL2](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)
