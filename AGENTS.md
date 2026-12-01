# Project guidance

Waveshare ESP32-S3 Explorer is a collection of approachable experiments for the **Waveshare ESP32-S3-Touch-LCD-1.54** touchscreen board.

## Before working

- Read `README.md` and the relevant guide under `docs/guide/` or `docs/`.
- Use the [Waveshare board documentation](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54) and its [Arduino](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Arduino) or [ESP-IDF](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/ESP-IDF) examples. Confirm the exact **touch variant**, pin assignments, and peripheral setup.
- Inspect existing code and configuration before changing them. Don't substitute pin mappings from a generic ESP32-S3 or another Waveshare board.

## Help a learner explore

- This is a **self-paced learning scaffold**, not a project to complete on the learner's behalf. Follow the participant's chosen chapter and pace.
- Begin with their intended behavior and a small, observable checkpoint. Explain, propose, and then seek approval before editing when the task is exploratory.
- Ask what they actually observed on their physical device. An assistant cannot infer that a successful build or upload proves the display worked.
- Help the participant understand the decision and next diagnostic rather than automatically changing several variables at once.
- They may choose any coding assistant, or none. Keep the project harness-neutral.

## Developing examples

- Start with a small working example. The initial display exercise uses Waveshare's `04_gfx_helloworld`.
- For the vendor's Arduino examples, begin with its documented **ESP32 by Espressif Systems 3.2.0** package and corresponding library versions (including **GFX_Library_for_Arduino v1.6.0** for the first display example). Confirm versions against the current vendor page before changing them.
- Prefer readable, incremental changes that people can understand and build upon.
- Record toolchain and library versions needed to reproduce a build.
- Distinguish what was compiled, uploaded, and **observed on a physical board**. Never invent test results.
- Document how to restore or recover firmware when applicable. Confirm the board and flash settings before uploading.
- Keep setup guides usable on macOS, Linux, and Windows; use native Windows USB flashing as a simple initial route before suggesting WSL2 USB forwarding.

## Local context

If `AGENTS.local.md` exists, consult it for relevant machine-specific instructions. It is optional, ignored by Git, and may need to be opened explicitly in some tools.

This repository is public. Keep private URLs, credentials, local infrastructure details, and workplace material out of committed files and shared outputs. Never store secrets in agent instructions.

## Working style and control

Explain unfamiliar hardware decisions and test assumptions against documentation or observed behavior. When something fails, report what was tried and what happened.

- Ask before installing system packages, making system-wide changes, erasing flash, uploading firmware, or modifying anything outside the active workspace.
- Do not commit, push, or publish learner changes without their approval.
- Preserve a known-good sketch; prefer a minimal, reviewable diff.
- Treat the board's factory firmware as replaceable only with an explicit, verified recovery path.
