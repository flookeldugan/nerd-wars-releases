# Nerd Wars: Attack On Mars (beta downloads)

**[Download the installer (NerdWars-Setup.exe)](https://github.com/flookeldugan/nerd-wars-releases/releases/latest/download/NerdWars-Setup.exe)**

Install it once. Nerd Wars then updates itself every time you start it, so you always have the same version as
everyone you play online.

## Before you install: turn off Smart App Control (Windows 11)

Windows 11's Smart App Control stops Nerd Wars and its installer from starting.

1. Open Windows Security: open Start and type **Windows Security**.
2. Click **App & browser control**, then **Smart App Control settings**.
3. Choose **Off**. If Windows asks you to confirm, click **Yes**.
4. Run `NerdWars-Setup.exe`. It asks you to tick a box to confirm that Smart App Control is off.

Windows 10 doesn't have Smart App Control. If Windows says "Windows protected your PC", click **More info**, then
**Run anyway**.

**Why:** Nerd Wars is made with the Unity engine and built with IL2CPP, which turns the game's code into C++ and
compiles it into a native file (GameAssembly.dll) that is new with every version. Smart App Control blocks programs
that Microsoft doesn't know yet and that carry no paid code-signing certificate. Every Unity game that its developer
hasn't code-signed is blocked the same way. It is not a virus warning.

## Uninstall

Settings → Apps → Nerd Wars → Uninstall.

This repo holds only the game's downloads and update files.
