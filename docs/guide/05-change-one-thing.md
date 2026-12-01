# 05 — Change one thing

**Outcome:** You can make one deliberate change, upload it, and compare what happened with what you expected.

The first example exists to give you a known starting point. You don't have to understand every line before you edit it. You do need to know *which line* you're changing and *how you'll tell whether it worked*.

## Make a safe copy

Before editing, use Arduino IDE's **Save As** or make a copy of the working `04_gfx_helloworld` sketch in your own workspace. An Arduino sketch normally lives in a folder matching its `.ino` file name. Preserve the original vendor example so you can compare or return to it.

If you're using Git, commit a known-good starting point in **your own workspace** before experimenting. You don't need to send a pull request to this repository.

## Your first hypothesis

The manufacturer example contains calls that draw the text `Hello World!`. Ask yourself:

> If I replace one displayed message with a word of my choice, what should I see after the next upload?

Open the source and locate the text-drawing calls. There is one in `setup()` and another in `loop()`. Notice the distinction:

- `setup()` runs after boot; it paints the initial screen.
- `loop()` repeats while the device is running.

Pick **one** occurrence to change. Keep the rest of the graphics initialization and board pin assignments intact. You could try your name, a joke, or a short greeting.

Then:

1. Predict which text will change and whether it will appear once or repeatedly.
2. Compile the edited sketch.
3. Review what changed. If using Git: `git diff`. If using an agent, ask for the exact diff.
4. Approve and perform the upload.
5. Watch the board. Did the result match your prediction?

If it differs, you now have a question to investigate. For example, perhaps you edited the message drawn once but the repeated message obscured it.

## Learn one idea, not every API

Trace just enough code to answer:

- What draws text? What decides its color and position?
- What happens only at startup? What happens repeatedly?
- How does uploading new firmware differ from updating a web page?

**Optional — ask your agent:**

> Inspect my copy of the Waveshare 04_gfx_helloworld sketch. Find the calls that draw Hello World, and explain the difference between the ones in setup and loop. I want to change only the repeating message to something I choose. Propose a minimal diff and tell me what I should observe. Wait for approval before editing or flashing.

**Checkpoint:** You can explain what you intended, what the source changed, what actually appeared on the board, and one thing you learned. That's a complete first project.

You can stop here, or continue with [06 — Invent a small experiment](06-invent-an-experiment.md).
