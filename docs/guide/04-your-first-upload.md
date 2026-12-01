# 04 — Your first upload

**Outcome:** You compile and upload an official Waveshare example and observe the display running your firmware.

This is the first step that changes the board's software. **Uploading a sketch overwrites the currently running firmware.** Explore the factory applications first if you want to see them, and bookmark [Waveshare's firmware recovery instructions](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Instructions-For-Use).

## Use the documented example

1. Open `Arduino/examples/04_gfx_helloworld` from the [official example package](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Arduino). Confirm that you're using the **Touch-LCD-1.54** package.
2. In Arduino IDE select **ESP32S3 Dev Module**, **16 MB flash**, and the appropriate partition scheme described by Waveshare. Select your connected USB port.
3. **Verify** (compile) before uploading. Fix errors one at a time and note any tool or library versions you change.
4. When you're ready to replace the firmware, choose **Upload**. If the board isn't detected, see [troubleshooting](../reference/troubleshooting-and-recovery.md) before changing unrelated settings.
5. After uploading, a reset or power cycle may be necessary. Look at the **physical display**.

According to Waveshare's published sketch, the display should cycle through colors and show repeated Hello World text. That's the documented expectation, **not a claim that we've run this sketch on your unit**.

For serial output, this board uses native USB; Waveshare says `Serial.println()` may need **USB CDC On Boot** enabled in Arduino IDE. Seeing text on the LCD does not require a working serial monitor.

## Notice what happened

- **Compiled:** the toolchain accepted your source code.
- **Uploaded:** the flashing tool reported success.
- **Observed:** the device actually displayed the expected output.

Those three observations answer different questions. Record which ones you can personally confirm.

If the upload fails, don't immediately erase flash or rewrite the partition table. First check the cable, port, selected board, and the manufacturer's BOOT-mode procedure.

**Optional — ask your agent:**

> I have compiled the official 04_gfx_helloworld example for the Waveshare ESP32-S3-Touch-LCD-1.54. Explain what will be replaced by uploading, what the expected screen behavior is, and the least invasive steps to recover if it doesn't run. Do not flash or erase until I approve. After the upload, ask me what I saw on the device.

**Checkpoint:** You can say whether compilation, upload, and display behavior were successful, separately.

Next: [05 — Change one thing](05-change-one-thing.md).
