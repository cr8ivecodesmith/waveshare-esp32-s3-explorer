# Optional setup — OpenCode on Windows (no WSL required)

**Outcome:** You can open this repository in OpenCode on Windows, connect your ChatGPT account, ask the agent to explain a file, and decide when it may edit something.

This is a beginner-friendly route for anyone who hasn't configured a coding agent yet. No previous OpenCode experience is assumed. The **simplest route is OpenCode Desktop**. An optional terminal route follows.

You don't need OpenCode to program the ESP32. You can follow the other chapters entirely through Arduino IDE. And if you're already comfortable with another coding assistant, use that instead.

## 1. Keep the first setup simple

For this exercise, let Windows handle both the agent and the USB-connected board:

- **OpenCode** works with files in a local Windows folder and can explain or modify them.
- **Arduino IDE** compiles and uploads the Waveshare sketch over the board's Windows COM port.
- **Your board** runs the uploaded firmware.

You **do not need to install Ubuntu or configure WSL2** for this route. If you already use WSL2, leave it alone for now. Running the agent in WSL2 while flashing from Windows is possible, but it adds path and USB questions we don't need to solve on day one.

## 2. Install OpenCode Desktop (recommended)

1. Visit the [official OpenCode installation page](https://opencode.ai/docs).
2. Find **Desktop** and download the **Windows x64** build, or **Windows ARM64** if your PC uses an ARM processor. Use the official link rather than a random download mirror.
3. Run the installer and start OpenCode Desktop. If Windows displays a security prompt, verify the publisher and downloaded source before proceeding.
4. Use the app's available **Connect / Providers** controls to connect to **OpenAI**. The exact UI labels may evolve.

This route avoids installing Node.js just for a coding assistant and doesn't require command-line installation. If you prefer the terminal version, use the alternative below.

### Alternative: install the native Windows CLI

The [OpenCode 2 installation guide](https://opencode.ai/docs) offers a standalone Windows CLI download. Download the appropriate Windows x64/ARM64 executable, extract it, then place the executable in a directory on your PATH. In a fresh **PowerShell** or **Windows Terminal** window, verify:

~~~powershell
opencode --version
~~~

If you already have Node.js and npm configured, the official OpenCode 2 docs also offer:

~~~powershell
npm install -g @opencode/cli
opencode --version
~~~

Neither method needs WSL2. Note that old OpenCode **V1** guides often recommend WSL and use different package names or installation scripts. Follow the **current OpenCode 2** docs rather than mixing V1 and V2 instructions. Don't install Node.js solely to use the standalone CLI.

## 3. Connect your ChatGPT account

OpenCode supports **ChatGPT Plus and Pro sign-in** through the OpenAI provider; you do not need to purchase or paste an OpenAI API key for that method. The account's available models and usage limits still apply.

In the terminal version:

1. Open PowerShell in a project folder and run `opencode`.
2. In OpenCode type `/connect`.
3. Select **OpenAI** → **Sign in with ChatGPT**.
4. Complete the browser sign-in with your ChatGPT account.
5. Return to OpenCode, type `/models`, and select an available OpenAI model.

Alternatively, initiate the provider flow without the terminal interface:

~~~powershell
opencode auth login openai
~~~

In OpenCode Desktop, use the corresponding provider-account connection screen, selecting **OpenAI** and **Sign in with ChatGPT** where offered. If the labels differ, follow [OpenCode's current provider instructions](https://opencode.ai/docs/providers).

**Important distinction:** “Sign in with ChatGPT” is not the same as entering an **OpenAI API key**. API access is a different billing path. You don't need **OpenCode Go** for this route either. If the ChatGPT option is absent or your account cannot use it, stop and check the official provider documentation and your plan eligibility; don't assume you need to buy credits.

**Checkpoint:** You can submit a simple question to a selected model and receive a reply. At this point your coding agent works—but you have not compiled or flashed any firmware.

## 4. Give it a project to read

Choose a Windows folder you own, such as `Documents\ESP32-Experiments`.

If you have **Git for Windows** installed, clone the public tutorial repository from PowerShell:

~~~powershell
cd "$HOME\Documents"
git clone https://github.com/cr8ivecodesmith/waveshare-esp32-s3-explorer.git
cd waveshare-esp32-s3-explorer
~~~

If `git` is not recognized, either install [Git for Windows](https://git-scm.com/downloads/win) or use GitHub's **Code → Download ZIP** option, extract it, and open that folder. Git isn't required to read the guide.

Open that folder in **OpenCode Desktop**, or run `opencode` while PowerShell is in the folder. Ask:

> Read README.md, AGENTS.md, and docs/guide/README.md. Explain what this repository is for, what the first observable hardware milestone will be, and which steps still require a person at the ESP32 board. Don't edit files or run commands yet.

Ask the agent to point to the actual source it used. If its answer is confusing, follow up: “Explain that more simply, and show me the relevant file.” This is a normal part of working with an agent.

**Checkpoint:** The assistant can read the repository and explain its purpose. You understand how to ask it to **inspect** versus **modify** files.

## 5. Meet the separate Arduino toolchain

OpenCode is a coding assistant—not the compiler or the USB flashing tool. To interact with the hardware, use [Chapter 02 — Prepare your workspace](02-prepare-your-workspace.md), the [Windows Arduino instructions](../development/windows.md), and [Chapter 04 — Your first upload](04-your-first-upload.md).

When Waveshare's Arduino example package is downloaded, tell OpenCode its **actual local folder**. Your assistant can then inspect the correct `04_gfx_helloworld` example instead of inventing a different display driver or pin mapping.

Start with an explanation:

> I downloaded the official Waveshare ESP32-S3-Touch-LCD-1.54 Arduino examples into [folder path]. Help me locate 04_gfx_helloworld and explain what will appear on the screen. Check its dependencies against the Waveshare Arduino guide. Do not change anything yet.

When ready to modify the sketch, **make a copy first**, ask the agent for a minimal diff, and review its proposed actions. The first flash replaces the currently installed application, so explore the factory firmware before uploading.

## 6. Common stumbling blocks

| What happened? | Try this first |
| --- | --- |
| Download or install looks different | Revisit the [current OpenCode 2 installation page](https://opencode.ai/docs); don't mix with OpenCode V1 |
| `opencode` is not recognized | Close and reopen PowerShell; check that your CLI executable's directory is on PATH. Desktop users can use the app directly |
| ChatGPT login option isn't shown | Confirm you selected **OpenAI** in the current provider UI, then check [provider documentation](https://opencode.ai/docs/providers) and your plan |
| No models appear after sign-in | Run `/models` after `/connect`; check the selected account and available models |
| The agent cannot find a file | Verify you opened the **repository folder**, not a random directory; show the exact path |
| Arduino IDE cannot find your ESP32 | Check the **Windows COM port**, USB data cable and the [Waveshare BOOT instructions](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Instructions-For-Use) |
| The project only exists inside WSL2 | For this first experiment, download/clone a copy into a normal Windows folder; don't configure USB passthrough just to start |
| An agent wants to install software or erase flash | Ask why, review the effect, and approve only if you understand the scope. An erase is not an ordinary troubleshooting step |

When asking for help, report **your Windows version, OpenCode version, which installation path you used, the exact error, and what you already tried**. Never post sign-in codes, API keys, or account credentials.

## What's next?

Return to [the self-paced guide](README.md), especially [Chapter 03 — Working with an agent](03-work-with-an-agent.md) and [Chapter 04 — First upload](04-your-first-upload.md).

Your next goal isn't to build a complete application. It's to make one change you can see on the physical display.

### Source links

- [OpenCode 2 installation: CLI and Desktop downloads](https://opencode.ai/docs)
- [OpenCode provider / ChatGPT sign-in documentation](https://opencode.ai/docs/providers)
- [OpenCode CLI provider commands](https://opencode.ai/docs/cli/providers)
- [Microsoft USB passthrough guide for WSL2 (optional, later)](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)
