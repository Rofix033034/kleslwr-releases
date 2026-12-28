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
| 1.0.0.52 | KlesLwR_Setup.exe (installer, the download above) | `b68101dda5e73fc30a2e5392c2fc945d69784aa75b6cce886de81f03612f56d2` | [0 detections](https://www.virustotal.com/gui/file/b68101dda5e73fc30a2e5392c2fc945d69784aa75b6cce886de81f03612f56d2) |
| 1.0.0.52 | KlesLwR.exe (portable app, what the in-app updater downloads) | `acd93bfcfdedec0d5e54b33855e6fb3d72d7286e3296e37a594863ccc0a28d82` | [0 detections](https://www.virustotal.com/gui/file/acd93bfcfdedec0d5e54b33855e6fb3d72d7286e3296e37a594863ccc0a28d82) |

In PowerShell: `Get-FileHash .\KlesLwR_Setup.exe -Algorithm SHA256` (or `.\KlesLwR.exe` for the portable app)

## Antivirus false positives

KlesLwR is new and unsigned, so SmartScreen may say "Unknown publisher" and some antivirus products may warn about it. If your antivirus flags a file from this repo, check its SHA-256 against the table above and tell us: open an issue here, email hi@kleslwr.com, or use the Discord linked on kleslwr.com.
