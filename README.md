# Waveshare ESP32-S3 Explorer

A collection of small projects and experiments for the [Waveshare ESP32-S3-Touch-LCD-1.54](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54). Start with a working example, change something, and see where curiosity takes you.

## Start here

**[Explore the device: a self-paced guide](docs/guide/README.md)** is a short route from first power-on to a personal experiment. It's designed for people with different levels of programming experience. You can follow it with your preferred coding assistant or without one.

| Step | Where to go |
| --- | --- |
| Meet the device and its factory demos | [01 — Meet the device](docs/guide/01-meet-the-device.md) |
| Install what you need | [02 — Prepare your workspace](docs/guide/02-prepare-your-workspace.md) |
| Get help from an agent, if you want | [03 — Work with a coding assistant](docs/guide/03-work-with-an-agent.md) |
| Run and modify the first display program | [04 — First upload](docs/guide/04-your-first-upload.md) and [05 — First change](docs/guide/05-change-one-thing.md) |
| Try an idea of your own | [06 — Invent an experiment](docs/guide/06-invent-an-experiment.md) |

You can stop after the first successful modification. None of the chapters is an assignment.

## The board

The touchscreen model includes a display, motion sensor, microphones, speaker, Wi-Fi, and Bluetooth LE. Most starter activities need only the board and a **data-capable USB-C cable**; **no microSD card is needed** for the first display example.

The beginner path uses Waveshare's Arduino `04_gfx_helloworld` example. If you'd rather use ESP-IDF, start with [Waveshare's ESP-IDF documentation](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/ESP-IDF).

## Already have a development setup?

Use the shorter [getting-started reference](docs/getting-started.md) or the operating-system-specific guides for [macOS](docs/development/macos.md), [Ubuntu/Linux](docs/development/linux.md), and [Windows](docs/development/windows.md).

There are [project ideas](docs/project-ideas.md) to browse and a [troubleshooting/firmware-recovery reference](docs/reference/troubleshooting-and-recovery.md). The [examples directory](examples/) will hold working examples as they're developed and verified.

## AI-assisted development

Use OpenCode, Codex, another agent, or no agent at all. For first-time agent users on Windows, see the optional [native Windows OpenCode + ChatGPT walkthrough](docs/guide/windows-opencode-chatgpt.md) (no WSL2 required). The repository includes [project guidance for coding agents](AGENTS.md) and an [optional local-context template](AGENTS.local.example.md).

An assistant can help you plan, edit code, and perhaps compile it. It **cannot confirm what appeared on your physical device** unless you supply that observation.

## Documentation and verification status

The tutorial series was prepared using manufacturer documentation and current repository sources, but **has not been validated by flashing and testing a physical board**. It identifies steps that participants need to verify themselves. Contributions with real OS, library, firmware and device observations are welcome.

## License

[Apache License 2.0](LICENSE)
