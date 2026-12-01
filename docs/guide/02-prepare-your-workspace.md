# 02 — Prepare your workspace

**Outcome:** Your computer has a development toolchain that can compile the manufacturer's first display example. You know which tools write code, build it, and send it to the device.

## Understand the roles

- **Editor or coding assistant:** helps you inspect and change code; can sometimes execute commands.
- **Arduino IDE and ESP32 board package:** compile source into firmware and upload it.
- **USB connection:** lets the computer communicate with the board.
- **ESP32 board:** runs the firmware after uploading. A successful chat response is not the same as a successful upload.

We'll use **Arduino/C++** as the common starting point because Waveshare publishes a specific display example. ESP-IDF is also supported, but isn't necessary for a first experiment.

## Start with your operating system

| Computer | Suggested first route | Platform notes |
| --- | --- | --- |
| Windows | Native **Arduino IDE** and USB COM port | [Windows setup](../development/windows.md) |
| macOS | Native **Arduino IDE** and USB port | [macOS setup](../development/macos.md) |
| Ubuntu / Linux | Native **Arduino IDE** and USB serial device | [Linux setup](../development/linux.md) |

If you already use **WSL2** on Windows, you can still use it for programming discussions and source files. But WSL does not automatically expose the attached ESP32 USB device. Start with native Windows flashing rather than debugging USB passthrough on day one. If you later need a WSL-only workflow, see [Microsoft's usbipd-win guide](https://learn.microsoft.com/en-us/windows/wsl/connect-usb).

## Install only what the first example needs

1. Install [Arduino IDE](https://www.arduino.cc/en/software).
2. Follow [Waveshare's Arduino guide for this exact device](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Arduino). It specifies **ESP32 by Espressif Systems 3.2.0** and the **ESP32S3 Dev Module** target. Avoid assuming newer board-package versions are compatible with these examples.
3. Download the **ESP32-S3-Touch-LCD-1.54** example package linked by Waveshare. Find `Arduino/examples/04_gfx_helloworld`.
4. For that example, use the documented **GFX_Library_for_Arduino v1.6.0** dependency from the vendor's package or the explicitly documented version. Waveshare includes additional libraries for other examples; you don't need to understand or run them all now.
5. In Arduino IDE, choose **ESP32S3 Dev Module** and **16 MB Flash**, then confirm the partition setting appropriate for the example in the Waveshare guide. Don't guess a partition layout from a different board.
6. Connect using a **data-capable** USB-C cable. Look for an available COM port on Windows, `/dev/cu.*` on macOS, or typically `/dev/ttyACM*` on Linux. The exact name depends on your system.

If you use a coding assistant to install packages, ask it to **inspect first and request approval** before system-level changes. You can do all these steps without an AI assistant.

## The first checkpoint is a build

Open `04_gfx_helloworld` and use the IDE's **Verify/Compile** action. If compilation succeeds, you've checked the software side. You have **not yet** shown that the program runs on your device; that's the next chapter.

If compilation fails, save the exact error and note which library or board version is installed. See the [troubleshooting reference](../reference/troubleshooting-and-recovery.md). Don't solve an unfamiliar build failure by upgrading everything at once.

**Optional — ask your agent:**

> I want to compile Waveshare's 04_gfx_helloworld for the ESP32-S3-Touch-LCD-1.54. Inspect my OS and installed tools first. Compare against the exact Waveshare Arduino guide, including its ESP32 board-package and graphics-library versions. Propose the smallest setup steps. Don't install anything or change system settings without asking. Explain how I can confirm compilation before flashing.

Next: [03 — Work with a coding assistant](03-work-with-an-agent.md), or jump to [04 — Your first upload](04-your-first-upload.md).
