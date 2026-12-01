# 01 — Meet the device

**Outcome:** You know which board you have, what it can do, and what it does before you change its software.

This board is a small computer, not a full desktop PC. It has an ESP32-S3 microcontroller, a 240 × 240 touchscreen, Wi-Fi and Bluetooth LE, microphones, a speaker, and a six-axis motion sensor. The point of this exercise isn't to memorize specifications. It's to notice possible ways of interacting with it.

## Look first

1. Confirm the marking says **ESP32-S3-Touch-LCD-1.54**. There is a similarly named *non-touch* model.
2. Read Waveshare's [assembly instructions](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Instructions-For-Use) before connecting the included battery. Install the supplied **PC insulating sheet** between the battery and circuit board as instructed. Don't use a damaged, swollen, or punctured battery.
3. Power the device with a suitable USB-C cable or its correctly connected battery. See what appears.
4. If factory firmware is present, explore the settings and motion-sensor demo. You don't need to connect Wi-Fi or create an external AI account to start.
5. Record one thing you observed and one thing you're curious about.

Waveshare documents a factory app launcher on the touch variant, with demonstrations such as Gravity Ball, a microphone spectrum analyzer, and an optional online AI assistant. What you see may depend on which firmware the seller installed.

**You don't need a microSD card** for the initial display tutorial. A card is needed for certain bundled media-player examples and can be useful later.

## A useful mental model

Think of three parts:

- **Inputs:** touch, buttons, motion, microphones, Wi-Fi messages.
- **Processing:** code running on the ESP32-S3 decides what to do.
- **Outputs:** pixels on the display, sound through the speaker, wireless messages.

Pick one input and one output. What would be a fun connection between them? A shake could roll a virtual die. A touch could start a timer. Wi-Fi data could become a tiny dashboard.

## Checkpoint

You can identify your exact board, describe an input and output, and say what you actually saw on first power-on. An unresponsive unit is an observation to investigate, not a reason to guess.

**Optional — ask your agent:**

> I'm exploring a Waveshare ESP32-S3-Touch-LCD-1.54, the touch model. Explain the difference between the ESP32-S3, its flash/PSRAM, and the peripherals. Suggest three tiny input-to-output experiments that need no extra hardware or microSD card. Don't write code yet.

Next: [02 — Prepare your workspace](02-prepare-your-workspace.md).
