# 06 — Invent a small experiment

**Outcome:** You can describe a behavior of your own and test a smallest working version, even if you don't finish a full application.

You've already seen the board run someone else's software and changed its behavior. What would make it yours?

## Begin with an interaction, not a technology list

Use a small sentence:

> When **[something happens]**, the device **[does something visible or audible]**.

For example:

| Idea | First observable version | Useful starting point |
| --- | --- | --- |
| A greeting badge | Display a personalized message | `04_gfx_helloworld` |
| A Wi-Fi explorer | Show nearby signal strength | `05_esp_wifi_analyzer` |
| A shake-to-roll die | Show a random number after movement | `03_qmi8658_example` plus a display example |
| A button counter | Increment a number after a press | `02_button_example` plus a display example |
| A focus timer | Count down visibly before adding sound | Display example; add touch or audio later |
| A digital pet | Draw one expression; change it after input | Display example; add touch or motion later |

These are **project ideas**, not ready-made solutions. Some require combining separate examples, which is a genuine engineering task. Browse [more project possibilities](../project-ideas.md) if you want to explore audio, Wi-Fi, or a connected companion.

## Shape the smallest useful slice

Before asking the agent to implement anything, decide:

1. **Input:** What starts the behavior? A button, touch, tilt, a timer, or a network response?
2. **Output:** What should you see or hear?
3. **Success:** What observation on the real board would convince you it works?
4. **Boundary:** What is intentionally *not* part of version one?

A shake-to-roll die doesn't initially need a fancy animation, settings, or online service. Showing a new number is enough to test the main idea.

If you're unsure which library or example to use, ask the agent to inspect the **exact vendor examples** rather than inventing generic GPIO assignments. A microcontroller's particular wiring matters.

## Discuss before building

**Optional — ask your agent:**

> I want to make a tiny [describe your idea] on the Waveshare ESP32-S3-Touch-LCD-1.54. Help me find the smallest behavior I can observe on the actual board. Use this model's official examples and hardware documentation. Identify any uncertain peripherals or library dependencies. Give me a short plan, a way to verify it, and what to defer. Don't implement it until we agree on the first slice.

Once you have a bounded plan, let the agent implement it—or write it yourself—and keep feedback loops short. If an attempt fails, reduce the problem: display only, then input only, then combine them.

## Connected experiments: one extra boundary

Wi-Fi, microphones, and AI services can be fun, but do not put passwords, API keys, workplace information, or private endpoints into a public repository or prompt. Use personal or dummy data and follow the service's authentication guidance. A cloud-hosted AI model is not running entirely on the ESP32.

**Checkpoint:** You can explain the intended behavior, the smallest experiment, the result, and what you'd try next. A partial prototype counts.

Next: [07 — Learn from the result](07-verify-recover-share.md).
