# KlesLwR

KlesLwR is a free-to-use (freemium) Windows desktop app for Roblox players: macros, Macro Studio, controller support, community presets, and optional Freeze & Lag tools. It is made by the KlesLwR Team.

This repo only hosts the official Windows installer. There is no source code here.

## Download

- Official site: https://kleslwr.com
- Latest installer: [KlesLwR_Setup.exe](https://github.com/Rofix033034/kleslwr-releases/releases/latest/download/KlesLwR_Setup.exe)

The app updates itself from inside KlesLwR after you install it.

## Freeze & Lag

Both are optional and off until you turn them on.

- **Freeze** pauses the Roblox process (process suspend) for a moment.
- **Lag** holds back Roblox's network traffic using the WinDivert driver. WinDivert is not included in the installer. KlesLwR downloads it on demand from the official WinDivert project (github.com/basil00/WinDivert) the first time you use Lag.

Some antivirus products call WinDivert a "hack tool", and Roblox may treat both features as cheating. Use them at your own risk.

## Verify your download

| Version | File | SHA-256 | VirusTotal |
| --- | --- | --- | --- |
| 1.0.0.38 | KlesLwR_Setup.exe (installer, the download above) | `d49e859d16164cb355f35a53a7851862508e008407431a306dcc7ffe9deaf5ad` | [0 detections](https://www.virustotal.com/gui/file/d49e859d16164cb355f35a53a7851862508e008407431a306dcc7ffe9deaf5ad) |
| 1.0.0.38 | KlesLwR.exe (portable app, what the in-app updater downloads) | `6917a3888f2f4912887270b0f1f7606d715d5d41112fdc0bec3ed2397568428e` | [0 detections](https://www.virustotal.com/gui/file/6917a3888f2f4912887270b0f1f7606d715d5d41112fdc0bec3ed2397568428e) |

In PowerShell: `Get-FileHash .\KlesLwR_Setup.exe -Algorithm SHA256` (or `.\KlesLwR.exe` for the portable app)

## Antivirus false positives

KlesLwR is new and unsigned, so SmartScreen may say "Unknown publisher" and some antivirus products may warn about it. If your antivirus flags a file from this repo, check its SHA-256 against the table above and tell us: open an issue here, email hi@kleslwr.com, or use the Discord linked on kleslwr.com.
