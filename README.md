# Boo Desktop

Boo is an animated Windows companion you can talk to or type to. It can chat, draft emails, help with supported desktop tasks, and spend its idle time reading, drinking coffee, or swinging across your screen.

**[Download Boo Setup 1.4.0 for Windows](https://github.com/VISMAY2005/boo-desktop/releases/latest/download/Boo-Setup-1.4.0.exe)** · 682 MB · [All releases](https://github.com/VISMAY2005/boo-desktop/releases)

![Boo Setup welcome screen](assets/setup.png)

## Install

1. Use Windows 10 22H2 or Windows 11 on an x64 PC. We recommend 16 GB of RAM and 10 GB of free disk space.
2. Close Boo if it is already open, then run the installer. It is unsigned, so Windows may show an unknown publisher warning.
3. Review the model terms and choose whether to include the optional Qwen model. Setup installs Boo and its bundled tools and downloads any missing AI models. Allow about 3.4 GB for Gemma 3 4B and another 1 GB for Qwen. An internet connection is needed for these downloads.
4. Open Boo from the setup wizard, desktop shortcut, or Start menu. Right-click Boo to open Settings and choose a skin, voice, or personality.

The EXE bundles Ollama’s CPU runtime, Whisper, local voices, Python, and Windows desktop helpers. Boo installs for the current Windows account. To remove it, open **Windows Settings → Apps → Installed apps**. Uninstalling leaves your profile and shared Ollama models on the PC.

## Shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl + Alt + Space | Type a message |
| Ctrl + Alt + D | Toggle hands-free listening |
| Ctrl + Alt + B | Bring Boo back |
| Ctrl + Alt + X | Stop the current task |

## Privacy and desktop controls

The microphone starts off, and continuous screen reading is off for new profiles. You can enable it in **Settings → Desktop**. Local speech and model inference run on your PC. Optional web features use the internet. Boo stores its profile and memories in plain text under `%APPDATA%\Boo`. Review AI-generated drafts and desktop actions before using them.

## Support and licenses

For installation problems or bugs, [open an issue](https://github.com/VISMAY2005/boo-desktop/issues/new/choose). Include your Boo version and Windows version. Leave out personal information and credentials.

This repository publishes Windows installers and release documentation. See [Boo’s license notice](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.txt). The release page includes a SHA-256 checksum and source archives for Piper and eSpeak NG.
