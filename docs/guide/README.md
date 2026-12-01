# Explore your ESP32-S3: a self-paced route

This is a set of small invitations to explore the [Waveshare ESP32-S3-Touch-LCD-1.54](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54). You can work with an AI coding assistant, use the Arduino IDE yourself, or combine both.

**The first goal is deliberately modest:** run a documented example on your board, change something visible, and understand enough of the process to decide what to try next. You do not need to become an embedded developer, finish every chapter, or build a polished application.

## Choose your route

| Chapter | What you should be able to do afterward |
| --- | --- |
| [01 — Meet the device](01-meet-the-device.md) | Identify the hardware and observe its starting behavior |
| [02 — Prepare your workspace](02-prepare-your-workspace.md) | Set up a supported Arduino environment for your operating system |
| [03 — Work with a coding assistant](03-work-with-an-agent.md) | Explain what you want, inspect an agent's plan, and control its actions |
| [04 — Your first upload](04-your-first-upload.md) | Compile and flash Waveshare's display example |
| [05 — Change one thing](05-change-one-thing.md) | Make a visible modification and verify it on the device |
| [06 — Invent a small experiment](06-invent-an-experiment.md) | Design and attempt one behavior of your own |
| [07 — Learn from the result](07-verify-recover-share.md) | Diagnose a problem, recover when needed, and share an observation |

**In a hurry?** Read 01, then follow 02 → 04 → 05. Chapter 03 is optional if you prefer not to use an agent. You can stop after any checkpoint.

If you already know your tooling, skip directly to the first upload. If you're new to coding, take your time: you can ask an assistant to explain each step before approving changes.

**New to coding agents on Windows?** Start with the optional [OpenCode + ChatGPT setup walkthrough](windows-opencode-chatgpt.md). It uses native Windows tools, so WSL2 isn't required.

## What you need

- The **Touch** model, not the similarly named LCD-only model
- A data-capable USB-C cable and a computer (Windows, macOS, or Linux)
- The [Waveshare Arduino example package](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Arduino)
- Optional: a coding assistant such as OpenCode or Codex

No microSD card, external sensor, paid API, or cloud deployment is needed for the first display exercise. If your kit includes a battery, follow the manufacturer's insulating-sheet and assembly instructions.

## How this guide works

Each chapter includes an **outcome**, a short activity, a **checkpoint** you can observe, and an optional **ask your agent** prompt. These aren't exams. If something fails, that is useful evidence, not a failed assignment.

Keep three kinds of claims distinct:

- **Documented:** manufacturer or tool documentation describes the procedure.
- **Built:** your computer compiled the program.
- **Observed:** you actually saw the expected behavior on your board.

At the time this series was written, the procedures were checked against current documentation and existing repository guidance, **not tested on the author's physical device**. Please report corrections with your OS, tool version, and observed behavior. See [troubleshooting and recovery](../reference/troubleshooting-and-recovery.md).

## Where the information comes from

- [Official board and hardware overview](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54)
- [Official Arduino setup and examples](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Arduino)
- [Official firmware and assembly guide](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Instructions-For-Use)
- [Platform setup notes in this repository](../getting-started.md)

Have fun changing your mind about what you want to build.
