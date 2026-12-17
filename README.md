# Deej for Windows

[**Download Deej.exe for Windows x64**](https://github.com/smashman65/Deej-Downloads/releases/latest/download/Deej.exe) · [Release history and file hashes](https://github.com/smashman65/Deej-Downloads/releases)

Control Windows audio with a USB slider mixer running deej-compatible firmware. This is a custom build based on [Omri Harel's deej](https://github.com/omriharel/deej).

1. Save `Deej.exe` in its own writable folder. Connect the mixer and open the EXE.
2. Look for the Deej icon in the system tray. It creates `config.yaml` and registers itself to open at Windows sign-in. Allow about a minute for the first port scan if the mixer uses a different COM port.
3. Right-click the tray icon and choose **Edit configuration** to change the sliders. The defaults are master volume, current app, web browsers, Discord and Spotify. If the sliders move backward, change `invert_sliders` to `false`.

## Updates

Deej checks on launch and every six hours. It downloads and verifies new builds in the background. Quit and reopen Deej to use a downloaded update immediately, or wait for your next sign-in. Your settings stay in place. Use **Check for updates** in the tray for a manual check.

To disable automatic downloads, create an empty file named `disable-auto-update.txt` next to the EXE. To disable sign-in launch, turn off Deej in Windows Startup Apps.

Only download the EXE. Deej reads `update.json` automatically. GitHub's generated source archives contain the download page and license. The EXE has no Windows publisher certificate, so SmartScreen may show a warning. Check the SHA-256 on the release page before opening it.

## License

MIT License

Copyright (c) 2020 Omri Harel

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
