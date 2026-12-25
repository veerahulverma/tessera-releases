# Tessera

A desktop browser with many separate profiles, workflows, schedules and AI agents, for Windows.

This repository holds the finished program only. Get it from the [latest release](https://github.com/veerahulverma/tessera-releases/releases/latest):

- **Tessera-Portable-….zip** runs without installing. Extract it to a folder and open `Tessera.exe`.
- **Tessera-Setup-….exe** installs it for your Windows account, and can update itself.

Profiles open in Google Chrome, or in Chrome for Testing, which Tessera downloads if you choose it.

The files are not signed with a Windows certificate yet, so Windows can warn about an unknown publisher. Tessera checks the signature of each update itself before it installs it. `latest.json` is what it reads for that.
