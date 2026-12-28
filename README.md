# Tessera

A desktop browser with many separate profiles, workflows, schedules and AI agents, for Windows and Mac.

This repository holds the finished program only. Get it from the [latest release](https://github.com/veerahulverma/tessera-releases/releases/latest):

- **Tessera-Portable-….zip** runs without installing. Extract it to a folder and open `Tessera.exe`.
- **Tessera-Setup-….exe** installs it for your Windows account, and can update itself.
- **Tessera-…-Mac.dmg** is for Macs with macOS 13 or newer, with a processor from Apple or from Intel. Open it and drag Tessera to **Applications**, or open it there to try it first.

Profiles open in Google Chrome, or in Chrome for Testing, which Tessera downloads if you choose it.

The files are not signed with a Windows certificate yet, so Windows can warn about an unknown publisher. A Mac does not open Tessera the first time: choose **Done**, then **Open Anyway** in **System Settings, Privacy & Security**. Tessera checks the signature of each update itself before it installs it. `latest.json` and `latest-mac.json` are what it reads for that.
