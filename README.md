# VesperDraw test builds

Pre-release builds of VesperDraw for invited testers. This repository holds only the installers; see [LICENSE.txt](LICENSE.txt) for the terms.

## What you need

- Windows 11, 64-bit
- An NVIDIA graphics card with at least 8 GB of video memory
- About 13 GB of free disk space, for the AI server and its models

## Installing

1. Open the [latest release](../../releases/latest) and download `VesperDraw-Setup-<version>.exe`.
2. Run it. The build isn't signed yet, so Windows SmartScreen may say it "protected your PC": click **More info**, then **Run anyway**.
3. VesperDraw installs for your user only (no administrator rights needed) and opens. It's in the Start menu from then on.

On first run, VesperDraw sets up its AI server (ComfyUI) from the Server panel: a download of about 13 GB, which only happens once.

## Updates

VesperDraw checks for a newer build each time it starts and downloads it in the background. When it's ready you can restart into it, or it installs the next time you close VesperDraw.

## Reporting a problem

Please include:

- The version, from **Help > About VesperDraw**.
- The logs: **Help > Open logs folder** opens the folder; send `main.log` and `comfy.log` (and the `.old.log` files if the problem was in your last session).
- What you did, what you expected, and what happened instead.

## Uninstalling

Use **Settings > Apps > Installed apps > VesperDraw > Uninstall**. Your projects stay in `Documents\VesperDraw`, the AI server and its models in `%USERPROFILE%\.vesper-draw`, and the settings, logs and recent projects list in `%APPDATA%\@draw\client`; delete those folders too to remove everything.
