# GrantCue Desktop

Official Windows installer, portable builds, and automatic-update packages for the GrantCue
desktop operator console. GrantCue's source repository remains private; this repository contains
only generated binary releases and their checksums.

## Install

- [Download GrantCueDesktop-win-Setup.exe](https://github.com/SamWylde/grantcue-desktop-releases/releases/latest/download/GrantCueDesktop-win-Setup.exe) for the one-click per-user installation.
- [Download GrantCueDesktop-win-Portable.zip](https://github.com/SamWylde/grantcue-desktop-releases/releases/latest/download/GrantCueDesktop-win-Portable.zip) to run the app from a writable folder without installing it.

Both packages are self-contained for Windows x64 and automatically check this repository for
updates. The installer adds desktop and Start Menu shortcuts. The portable build updates in place.

## Verify downloads

Every release includes `SHA256SUMS.txt`. From PowerShell, compare a download with the published
checksum:

```powershell
Get-FileHash .\GrantCueDesktop-win-Setup.exe -Algorithm SHA256
```

The initial packages are not Authenticode-signed, so Windows SmartScreen may display an
unknown-publisher warning. Confirm the hash before running a downloaded file.

