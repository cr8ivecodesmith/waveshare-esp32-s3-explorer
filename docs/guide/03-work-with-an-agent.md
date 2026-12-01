# 03 — Work with a coding assistant

**Outcome:** You can use a coding assistant as a collaborator without confusing its suggestions with verified behavior on your device.

This chapter is optional. You can do every activity directly in the Arduino IDE.

## Choose the surface you already understand

- **OpenCode:** a terminal or desktop coding agent; see its [current setup instructions](https://opencode.ai/docs) and [provider instructions](https://opencode.ai/docs/providers/). Its OpenAI provider supports **Sign in with ChatGPT** for eligible Plus/Pro plans without an API key. Other providers and models may use different billing. **On Windows and new to agents?** Follow our [step-by-step native Windows OpenCode guide](windows-opencode-chatgpt.md), including ChatGPT sign-in.
- **Codex in ChatGPT Desktop:** on supported Windows and macOS versions, open the Codex workspace and connect your project. See [OpenAI's desktop-app instructions](https://help.openai.com/en/articles/20001276-moving-to-the-new-chatgpt-desktop-app). The coding workspace, not an ordinary chat alone, is what can inspect and edit local project files.
- **Another harness:** fine. The method is more important than the interface.

A coding assistant is not a prerequisite. It also cannot physically verify your screen or press your BOOT button for you.

## Make the project discoverable

Clone this repository if you'd like to work with its documents and agent guidance:

~~~bash
git clone https://github.com/cr8ivecodesmith/waveshare-esp32-s3-explorer.git
cd waveshare-esp32-s3-explorer
~~~

Open the folder in your assistant, and ask it to read `README.md`, `AGENTS.md`, and the chapter you're following. The **official Waveshare example package is separate**; tell the agent where you downloaded it. Prefer keeping your own sketches in a separate personal workspace or branch instead of editing a shared upstream copy.

For optional machine-specific notes, see `AGENTS.local.example.md`; the real `AGENTS.local.md` is git-ignored. Don't put passwords or tokens there.

## Begin with inquiry, not delegation

Try:

> Read README.md, AGENTS.md, and docs/guide/README.md. Explain the first observable milestone for my ESP32-S3-Touch-LCD-1.54 and what evidence would confirm it. Locate the relevant manufacturer's display example. Please do not edit files or run installation or flashing commands yet.

Ask what the agent knows **from files** and what it is only **assuming**. Make sure it's working with the *touch* model, not a generic ESP32-S3 sketch or an unrelated Waveshare display.

Once the environment is ready:

> Help me make one small, understandable change to a *copy* of the working display example. Show me the change and tell me how to compile it. Don't upload, erase flash, commit, or push without my explicit approval. Afterward, ask me what appeared on the physical display.

You can then compare the plan, code change, compilation result, and your own observation. They are different kinds of evidence.

## A good boundary for experimentation

**Explore → propose → approve → build → observe → adjust.** You can let an agent perform routine actions while still reviewing important decisions. Ask for a smaller step whenever its answer becomes hard to follow.

**Checkpoint:** You can ask the agent for an explanation, find the actual file it proposes to change, and decide whether to allow the action.

Next: [04 — Your first upload](04-your-first-upload.md).
