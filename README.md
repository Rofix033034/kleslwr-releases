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
| 1.0.0.37 | KlesLwR_Setup.exe (installer, the download above) | `4cd89b726a60b5e0c5283275a983619d379752e427853d8f0b1c2e4ccc7f028e` | [0 detections](https://www.virustotal.com/gui/file/4cd89b726a60b5e0c5283275a983619d379752e427853d8f0b1c2e4ccc7f028e) |
| 1.0.0.37 | KlesLwR.exe (portable app, what the in-app updater downloads) | `f33df92e54409c26ca9b9ccc9628d0d142dfbf635164f4949388867b854bd85d` | [0 detections](https://www.virustotal.com/gui/file/f33df92e54409c26ca9b9ccc9628d0d142dfbf635164f4949388867b854bd85d) |

In PowerShell: `Get-FileHash .\KlesLwR_Setup.exe -Algorithm SHA256` (or `.\KlesLwR.exe` for the portable app)

## Antivirus false positives

KlesLwR is new and unsigned, so SmartScreen may say "Unknown publisher" and some antivirus products may warn about it. If your antivirus flags a file from this repo, check its SHA-256 against the table above and tell us: open an issue here, email hi@kleslwr.com, or use the Discord linked on kleslwr.com.
