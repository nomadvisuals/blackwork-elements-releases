# Blackwork Elements for macOS and Windows

Blackwork Elements is the desktop app of [Blackwork](https://blackwork.pro): a curated archive of historical engravings, illustrations and visual references for artists, designers and researchers.

- Browse and search the archive.
- Save Favorites and boards, synced with your Blackwork account.
- Download artwork or drag it straight into your design apps.
- Explore the archive through time, place and theme in Atlas.
- Use the built-in tools: Tattoo Mockup, Sticker Maker, Stencil and Composition.

This repository only hosts the downloads. The app's source code is not public.

## Preview

The macOS and Windows apps are **previews**. The macOS app is not yet notarized by Apple and the Windows installer is not yet signed, so your computer asks you to confirm the first time (see [Install on macOS](#install-on-macos) and [Install on Windows](#install-on-windows)).

The app tells you when a new version is available. Updates are manual: download the new version and install it over the old one.

## Download

The easiest way is the [download page](https://blackwork.pro/elements/download), which always has the newest version for macOS and Windows.

You can also pick a file from [Releases](https://github.com/nomadvisuals/blackwork-elements-releases/releases):

| Your computer | Release | File |
|---|---|---|
| Mac with Apple Silicon (M1 or newer) | `v<version>` | `Blackwork-Elements-<version>-arm64.dmg` |
| Mac with Intel | `v<version>` | `Blackwork-Elements-<version>-x64.dmg` |
| Windows, 64-bit | `win-v<version>` | `Blackwork-Elements-Setup-<version>-x64.exe` |

Windows versions are marked **Pre-release** on GitHub. The release marked **Latest** is always the macOS one.

**Which Mac do I have?** Apple menu → **About This Mac**. "Chip: Apple M…" means Apple Silicon; "Processor: Intel…" means Intel.

**Requirements:** macOS 13 Ventura or later, or 64-bit Windows.

## Install on macOS

1. Open the downloaded `.dmg` and drag **Blackwork Elements** into **Applications**.
2. Open **Applications** and double-click **Blackwork Elements**. macOS says "Blackwork Elements" could not be opened. Click **Done**, not **Move to Bin**.
3. Open **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway** next to the message about Blackwork Elements. Confirm with your password or Touch ID.
4. The app opens. Later launches open normally, without this step.

If macOS says the app "is damaged and can't be opened", don't open it: delete it and download it again. If it happens again, write to us at hello@blackwork.pro.

## Install on Windows

1. Open the downloaded `.exe` file.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.
3. Follow the installer, then open **Blackwork Elements** from the Start menu.

If there is no **Run anyway** button, Smart App Control may be blocking the installer because it isn't signed yet. Please don't turn off your Windows protection for it: write to us at hello@blackwork.pro.

## Check the download (optional)

Every release has a `SHA256SUMS.txt` file. The value you get below must match the line for your file.

On macOS, in Terminal:

```sh
cd ~/Downloads
shasum -a 256 Blackwork-Elements-<version>-arm64.dmg
```

On Windows, in PowerShell:

```powershell
cd ~\Downloads
Get-FileHash .\Blackwork-Elements-Setup-<version>-x64.exe -Algorithm SHA256
```

PowerShell shows the value in capital letters. That is fine: only the letters and numbers need to match.

## Privacy, terms and support

- Privacy: https://blackwork.pro/privacy
- Terms: https://blackwork.pro/terms
- Support: hello@blackwork.pro
- Security issues: see [SECURITY.md](SECURITY.md)

## License

Blackwork Elements is proprietary software. © 2026 Blackwork. All rights reserved. See [TERMS.md](TERMS.md).
